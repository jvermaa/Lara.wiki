# Configuration

Lara needs no configuration file. The menu bar covers the everyday settings, and environment variables cover the rest.

## In the menu

| Setting | Where | Remembered |
| --- | --- | --- |
| Model tier (full or lite) | **Model** submenu | Yes |
| Full access or Safe mode | The mode item below the status line | Yes, in `~/Library/Application Support/Vector/guard-mode` |
| Pause listening | **Pause** (⌘P) | No |

`vector mode owner` and `vector mode safe` change the same saved mode from the terminal. See [[Safety Model]] for what
each mode allows.

## Environment variables

The `vector` CLI reads these from your shell. For the app, see [Setting them for the app](#setting-them-for-the-app).

### Model and server

| Variable | Default | Meaning |
| --- | --- | --- |
| `VECTOR_TIER` | `full` (or the app's saved choice) | `full` or `lite`. Overrides the menu choice. |
| `VECTOR_MODEL` | newest snapshot in `~/.cache/huggingface/hub` | Path to the GGUF to load. |
| `VECTOR_MMPROJ` | `app/models/mmproj-Qwen3.6-35B-A3B-BF16.gguf` | Path to the vision projector (full tier only). |
| `VECTOR_SERVER_BIN` | `vendor/llama.cpp/build/bin/llama-server`, next to `app/` | Path to the llama-server binary. |
| `VECTOR_PORT` | `8791` | Port of the local model server. The host is always 127.0.0.1. |
| `VECTOR_CTX` | `16384` | Context window passed to the server. Also lowers the reset point to 1,400 below it. |
| `VECTOR_RESET_AT` | `15000` | Token count at which Lara starts a fresh session. |

### Command loop

| Variable | Default | Meaning |
| --- | --- | --- |
| `VECTOR_MAX_STEPS` | `8` | Most act-and-check steps for one command. |
| `VECTOR_MAX_RETRIES` | `2` | Most retries for one step. |
| `VECTOR_COMMAND_SECONDS` | `60` | Time limit for one command. When it runs out, Lara says what it did and where it got stuck. |
| `VECTOR_MODE` | saved mode | `owner` (Full access) or `safe`, for this process only. Cannot leave Safe mode during a test run. |
| `VECTOR_HARD_GUARD` | | `off` is the same as `VECTOR_MODE=owner`. |
| `VECTOR_LOCATION_ROOT` | your home folder | Folder that "Desktop", "Documents", "Downloads" and similar names resolve inside. |
| `VECTOR_EVENT_CALENDAR` | the default calendar | Calendar for new events when the command does not name one. |

### Voice and output

| Variable | Default | Meaning |
| --- | --- | --- |
| `VECTOR_PTT_KEY` | `right_option` | Push-to-talk key: `right_option`, `left_option`, `right_command`, `right_control`, `right_shift`, `fn`, `f13` to `f19`, or `keycode:<n>`. |
| `VECTOR_SPEAK` | on | `off` stops Lara from speaking its replies. Replies are spoken only for voice commands. |
| `VECTOR_VOICE_ID` | system voice | Identifier of the `AVSpeechSynthesisVoice` to speak with. |
| `VECTOR_VOICE_NO_DOWNLOAD` | | Set to forbid downloading the speech model. |
| `VECTOR_NO_OVERLAY` | | `1` turns off the on-screen overlays (highlights of the control being acted on). |

### Paths and processes

| Variable | Default | Meaning |
| --- | --- | --- |
| `VECTOR_ROOT` | found by walking up from the current folder to one that holds `app/Package.swift` | The folder that contains `app/` and `vendor/`. |
| `VECTOR_LOGS` | `app/logs` | Log folder. |
| `VECTOR_TMP` | `app/tmp` | Scratch folder: server pid, daemon socket, test fixtures. |
| `VECTOR_SOCKET` | `app/tmp/vector.sock` | Unix socket of `vector daemon`. |
| `VECTOR_APP_NO_START` | | `1` opens the app without starting the assistant. |

### For development and tests

| Variable | Meaning |
| --- | --- |
| `VECTOR_MOCK=1` | Use a mock model and screen instead of the real ones. |
| `VECTOR_CONFIRM=allow` or `deny` | Answer every confirmation automatically. For tests only. |
| `VECTOR_TEST=1`, `VECTOR_LIVE=1` | Mark a test run (latches Safe mode). `VECTOR_LIVE=1` also enables the live tests that drive real apps. |
| `VECTOR_GROUNDING_EVAL=1` | Run the vision grounding evaluation. |
| `VECTOR_MODELS_DIR` | Where `download_models.sh` puts the projector. |
| `VECTOR_INSTALL_DIR` | Where `build_app.sh` installs the bundle when the checkout is below a `*.app` folder. Default `/Users/Shared/Vector`. |
| `SIGN_IDENTITY`, `CONFIG` | Signing identity and `debug`/`release` for `build_app.sh`. |

## Setting them for the app

Apps opened from Finder or the Dock do not see your shell's variables. Either pass them when you open the app:

```sh
open --env VECTOR_PTT_KEY=f13 --env VECTOR_SPEAK=off build/Vector.app
```

or set them for your login session, then quit and reopen Lara:

```sh
launchctl setenv VECTOR_PTT_KEY f13
launchctl unsetenv VECTOR_PTT_KEY      # to undo
```

> If you open the app from a shell where `CLAUDECODE` is set (for example, a terminal inside an AI coding tool), Lara
> treats the run as a test and stays in Safe mode. Open it from Finder or a clean shell.

## Files Lara writes

| Path | What |
| --- | --- |
| `app/logs/app.log` | The app's log. **Open logs** (⌘L) opens the folder. |
| `app/logs/llama-server.log` | The model server's output. |
| `app/logs/guard.jsonl` | One JSON line per guard decision. |
| `app/logs/tests/`, `app/logs/sim/` | Test and simulation results. |
| `app/tmp/` | Server pid, daemon socket, test fixtures. |
| `~/Library/Application Support/Vector/` | The saved mode. |

All of these stay on your Mac. `logs/` and `tmp/` are git-ignored.
