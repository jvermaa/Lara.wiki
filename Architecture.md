# Architecture

Lara is a Swift package with one dependency, [FluidAudio](https://github.com/FluidInference/FluidAudio) (speech), plus
a separately built `llama-server`. Everything runs in two processes on your Mac: the app (or the `vector` CLI) and the
model server, which listens only on 127.0.0.1.

## From key press to action

```mermaid
sequenceDiagram
    participant You
    participant Voice as VectorVoice
    participant Loop as TaskLoop
    participant Screen as VectorScreen
    participant Model as llama-server
    participant Gate as VectorSafety
    participant Exec as Executors

    Screen-->>Model: screen changes pushed ahead of time (prompt cache)
    You->>Voice: hold right Option, speak, release
    Voice->>Loop: transcript (Parakeet, on device)
    Loop->>Model: command turn
    Model-->>Loop: one JSON action (grammar-constrained)
    Loop->>Gate: check(action, screen, command)
    Gate-->>Loop: allow / confirm / block
    Loop->>Exec: run the action
    Exec-->>Loop: result
    Loop->>Screen: wait for the screen to react, read the change
    Loop->>Model: what changed; next action, or done
```

1. **Listen.** While you hold the push-to-talk key, `PushToTalk` records from the microphone. On release,
   `ParakeetTranscriber` turns the audio into text on the Neural Engine.
2. **See.** `AXScreenWatcher` keeps a compact list of the controls in the front window, read through the accessibility
   tree and kept up to date from accessibility notifications. Each control gets a short number (a ref) that stays the
   same while the window lives. When the tree is thin, on-device text recognition adds the visible text lines.
3. **Decide.** The model gets the command and replies with exactly one action, such as `press 12`, `type_text`,
   `calendar_add_event` or `say`. A grammar built from the action schema (`ActionGrammar`) makes any other output
   impossible, and limits refs to ones on the screen.
4. **Check.** The safety gate decides whether the action may run, must be confirmed, or is refused. See
   [[Safety Model]].
5. **Act.** The matching executor runs it.
6. **Check again.** The loop waits for the screen to react, sends the model only what changed, and asks for the next
   action. It stops at `done`, `no_match` or `say`, after 8 steps, after 60 seconds, or when you stop it.

## Keeping it fast

- **One session, append-only.** `LlamaSession` keeps a fixed prefix (system prompt, action schema, stable facts) and an
  append-only log, and sends raw text to llama-server's `/completion` endpoint with the prompt cache on. Each turn the
  server evaluates only the new tokens. Every call checks the server's reused-token count, so a cache miss shows up in
  the logs.
- **Work ahead.** Screen changes are pushed into the cache in the background, for example while you are still
  speaking, so the command turn pays only for its own tokens.
- **Deltas, not screenshots.** After the first full list, the model sees only what changed.
- **Reset near the limit.** Close to 15,000 tokens the session resets to the prefix and resends the current screen.
- **No thinking tokens.** The server runs with `--reasoning off`; one short JSON action per turn.

On the test Mac (M1 Pro, full tier) the median from typed command to first action was 623 ms, and from end of speech
to first action 758 ms.

## Finding a control

`GroundingChain` answers "where is the thing called X" in three tiers, cheapest first:

1. accessibility targets (labels, roles, values);
2. on-device text recognition of a window capture;
3. the vision model (full tier only), given the same capture. This takes about 11 seconds, so it is the last resort.

## Executors

| Module | Does |
| --- | --- |
| `VectorActions` | Press, set a value, type, key combos, scroll, open and quit apps, menu paths, files and folders (Finder) |
| `VectorApps` | Calendar through EventKit; Mail and Music through AppleScript; Spotify through its web player; screenshots and screen recordings through `screencapture` |
| `VectorBrowser` | Safari and Chrome pages through JavaScript sent by Apple Events: read the page, click, fill, navigate |
| `VectorGrounding` | The grounding chain above |
| `VectorOverlay` | The HUD and the highlight drawn around the control being acted on |

App-specific actions such as `calendar_add_event` or `mail_compose` exist because scripting an app is faster and more
reliable than clicking through it. When there is no such action, Lara clicks and types like a person would.

## Modules

```
VectorCore        shared types and protocols: Action, ScreenSnapshot, Config, GuardMode, ...
├── VectorModel       llama-server process, session, prompt, grammar
├── VectorScreen      accessibility tree reader and watcher, compact screen text
├── VectorVoice       push-to-talk, Parakeet transcription, speech output
├── VectorActions     UI executor, task loop, files, menus
├── VectorApps        Calendar, Mail, Music, capture
├── VectorBrowser     browser bridge, page actions, browser guard
├── VectorGrounding   OCR and vision grounding
├── VectorSafety      safety gate, intent check, Safe mode, input monitor
└── VectorOverlay     HUD and highlights
VectorKit         wires the modules into an Assistant; daemon; setup; test runner; simulator
├── vector        command line tool
└── VectorApp     menu bar app (LSUIElement)
```

Each module depends only on `VectorCore`. `VectorKit` is the only place that knows about all of them, and every
dependency of `Assistant` is a `VectorCore` protocol, so tests and `vector sim` swap in mocks or recorders.

## Processes and files

- **The app** starts and owns `llama-server`. If a `vector daemon` is running, the app hands commands to it instead.
- **The daemon** (`vector daemon`) keeps one assistant loaded and answers on a Unix socket at `app/tmp/vector.sock`.
- **The model server** is adopted rather than duplicated if one with the same model is already healthy on the port.

| Path | Contents |
| --- | --- |
| `app/logs/app.log` | App log |
| `app/logs/llama-server.log` | Server output |
| `app/logs/guard.jsonl` | Every safety decision, one JSON line each |
| `app/tmp/` | Pid files, socket, captures, test fixtures |

## Tests

- `swift test` runs the offline unit tests. Tests that drive real apps skip themselves unless `VECTOR_LIVE=1`.
- `vector test` runs the acceptance suites against real apps. See [[CLI]].
- `vector sim` runs scripted dialogues through the real model on recorded screens, with nothing executed.
