# Configuration

This page tells you how to change Lara's settings. There is no configuration file.

## Menu

- **Model**: the model tier (kept).
- Mode item: Full access or Safe mode (kept in `~/Library/Application Support/Vector/guard-mode`). Also `vector mode owner|safe`.
- **Pause** (⌘P): pause listening (not kept).

## Environment variables

The CLI reads these from your shell. For the app, see [below](#set-variables-for-the-app).

Variable (default) | Use
--- | ---
`VECTOR_TIER` (`full`) | `full` or `lite`. Overrides the menu.
`VECTOR_MODEL` (newest snapshot in `~/.cache/huggingface/hub`) | GGUF path
`VECTOR_MMPROJ` (`app/models/mmproj-Qwen3.6-35B-A3B-BF16.gguf`) | Vision projector
`VECTOR_SERVER_BIN` (`vendor/llama.cpp/build/bin/llama-server`) | Server binary
`VECTOR_PORT` (`8791`) | Port on 127.0.0.1
`VECTOR_CTX` (`16384`) | Context window. Reset is 1,400 below it.
`VECTOR_RESET_AT` (`15000`) | Tokens for a new session
`VECTOR_MAX_STEPS` (`8`) | Steps for one command
`VECTOR_MAX_RETRIES` (`2`) | Retries for one step
`VECTOR_COMMAND_SECONDS` (`60`) | Time limit for one command
`VECTOR_MODE` (saved mode) | `owner` or `safe`, for this process. A test stays in Safe mode.
`VECTOR_HARD_GUARD` | `off` is `VECTOR_MODE=owner`
`VECTOR_LOCATION_ROOT` (home folder) | Root of "Desktop" and other folder names
`VECTOR_EVENT_CALENDAR` (default calendar) | Calendar for new events
`VECTOR_PTT_KEY` (`right_option`) | `right_option`, `left_option`, `right_command`, `right_control`, `right_shift`, `fn`, `f13` to `f19`, `keycode:<n>`
`VECTOR_SPEAK` (on) | `off` stops spoken replies
`VECTOR_VOICE_ID` (system voice) | `AVSpeechSynthesisVoice` identifier
`VECTOR_VOICE_NO_DOWNLOAD` | Blocks the speech model download
`VECTOR_NO_OVERLAY` | `1` removes the highlights
`VECTOR_ROOT` (first folder above with `app/Package.swift`) | Folder with `app/` and `vendor/`
`VECTOR_LOGS` (`app/logs`) | Logs
`VECTOR_TMP` (`app/tmp`) | Pid, socket, test fixtures
`VECTOR_SOCKET` (`app/tmp/vector.sock`) | Daemon socket
`VECTOR_APP_NO_START` | `1`: no assistant
`VECTOR_MOCK=1` | Mock model and screen
`VECTOR_CONFIRM=allow` or `deny` | One answer to all confirmations
`VECTOR_TEST=1`, `VECTOR_LIVE=1` | Test mode, Safe mode locked. `VECTOR_LIVE=1` enables live tests.
`VECTOR_GROUNDING_EVAL=1` | Grounding evaluation
`VECTOR_MODELS_DIR` | Projector folder for `download_models.sh`
`VECTOR_INSTALL_DIR` (`/Applications`) | `build_app.sh` install folder below a `*.app` folder
`SIGN_IDENTITY`, `CONFIG` (`debug`/`release`) | For `build_app.sh`

## Set variables for the app

Apps from Finder or the Dock do not see shell variables. Do one of these:

- `open --env VECTOR_PTT_KEY=f13 --env VECTOR_SPEAK=off build/Vector.app`
- `launchctl setenv VECTOR_PTT_KEY f13`, then open Lara again. Undo: `launchctl unsetenv VECTOR_PTT_KEY`.

If `CLAUDECODE` is set, Lara stays in Safe mode. Open Lara from Finder or a clean shell.

## Files Lara writes

- **Logs:** `app/logs/` (`app.log`, `llama-server.log`, `guard.jsonl`, `tests/`, `sim/`). **Open logs** (⌘L) opens it.
- **Saved mode:** `~/Library/Application Support/Vector/`.
- **All files stay on your Mac.**
