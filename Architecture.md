# Architecture

- Lara is a Swift package. Its one dependency is [FluidAudio](https://github.com/FluidInference/FluidAudio) (speech).
- Two processes operate on your Mac: the app (or the `vector` CLI) and `llama-server`, on 127.0.0.1 only.

## The loop

1. **Listen.** `PushToTalk` records while you hold the key. `ParakeetTranscriber` changes the audio to text.
2. **See.** `AXScreenWatcher` keeps a list of the controls in the front window, from the accessibility tree. Each control has a number (a ref).
3. **Decide.** The model sends one action, for example `press 12` or `say`. A grammar (`ActionGrammar`) permits only valid actions and refs.
4. **Check.** The safety gate lets the action occur, asks you to confirm, or blocks it ([[Safety Model]]).
5. **Act.** An executor does the action.
6. **Check again.** Lara sends the screen change and gets the next action. It stops at `done`, `no_match` or `say`, 8 steps, 60 seconds, or when you stop it.

## Speed

- `LlamaSession` keeps one session with a fixed prefix. The server reads only the new tokens (prompt cache).
- Lara sends screen changes to the cache while you speak.
- The model sees only the screen changes, not screenshots.
- Near 15,000 tokens, the session goes back to the prefix.
- Median time to the first action (M1 Pro, full tier): 623 ms typed, 758 ms spoken.

## Find a control

`GroundingChain` tries three tiers, fastest first:

1. Accessibility labels, roles and values
2. Text recognition of a window capture
3. The vision model (full tier only, about 11 seconds)

## Modules

All modules use `VectorCore`. `VectorKit` connects them for `vector` (CLI) and `VectorApp` (menu bar app).

Module | Does
--- | ---
`VectorModel` | `llama-server`, session, prompt, grammar
`VectorScreen` | Accessibility tree reader
`VectorVoice` | Push-to-talk, transcription, speech
`VectorActions` | Press, type, keys, scroll, apps, menus, files
`VectorApps` | Calendar, Mail, Music, Spotify, screen capture
`VectorBrowser` | Safari and Chrome pages through Apple Events
`VectorGrounding` | Text recognition and vision grounding
`VectorSafety` | Safety gate, Safe mode, input monitor
`VectorOverlay` | HUD and highlights

App actions such as `calendar_add_event` are faster than clicks. If there is no app action, Lara clicks and types.

## Processes

- **The app** starts `llama-server`. If `vector daemon` operates, the app sends commands to it.
- **The daemon** keeps one assistant loaded on `app/tmp/vector.sock`.
- Logs: see [[Configuration]].

## Tests

- `swift test`: offline unit tests. Live tests are skipped unless `VECTOR_LIVE=1`.
- `vector test`: test suites on real apps ([[CLI]]).
- `vector sim`: scripted dialogues through the real model on recorded screens, with no actions.
