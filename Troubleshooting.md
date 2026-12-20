# Troubleshooting

- **Logs:** **Open logs** (⌘L) opens `app/logs/` (`app.log`, `llama-server.log`, `guard.jsonl`).
- **Server status:** `vector status`.
- **Security bug:** report it privately ([SECURITY.md](https://github.com/jvermaa/Lara/blob/main/SECURITY.md)).

## Model server

- `no llama-server binary at …`: build llama.cpp ([[Installation]]), or set `VECTOR_SERVER_BIN`.
- `model not found: …`: do `scripts/download_models.sh --verify-only`, or set `VECTOR_MODEL`.
- `llama-server exited while loading; see …/llama-server.log`: read the log.
  - Low memory: close apps, or select **Model → Lite**.
  - Unknown flag: use llama.cpp commit `7b6f97f`.
  - Damaged file: do `--verify-only`.
- `port 8791 already serves A, wanted B; stop that server first`: do `vector stop --server`, or set `VECTOR_PORT`.
- `llama-server not healthy after 300 s`: free memory, or use the lite tier.
- **Slow after some time:** look for "cache misses N" in `app.log`.

## Permissions

- **On in System Settings, but "missing":** the grant is for an old signature.
  1. Remove Lara from the list (minus button).
  2. Build again with your usual identity ([[Installation]]).
  3. Grant again. Reset all: `tccutil reset All app.vector.Vector`.
- **Asks again after each build:** the build is ad hoc. Use a signing identity ([[Installation]]).
- **Automation error -1743, no dialog:** open `/Applications/Lara.app`. If you denied it: `tccutil reset AppleEvents app.vector.Vector`.
- **Screen Recording asks again:** click Allow.
- **`vector screen` cannot read the screen:** grant Accessibility to your terminal app.
- **Web pages:** enable "Allow JavaScript from Apple Events" ([[Permissions]]).

## Voice

- **First command is slow:** the speech model compiles one time (27 to 46 seconds).
- **Right Option has no effect:** examine Input Monitoring and Microphone. Make sure that Lara is not paused. Or set `VECTOR_PTT_KEY`.
- **Lara hears itself:** set `VECTOR_SPEAK=off`.

## Build

- `only N MB free on the Data volume; refusing to build (need 1.5 GB)`: make space, for example `rm -rf .build .build-shared`.
- **Swift version errors:** use Swift 6 (Xcode 16+). Select an Xcode: `sudo xcode-select -s /Applications/Xcode.app`.

## More help

- **Incorrect control:** open an issue with the command, the app and the `app.log` lines.
- **Does not stop:** press Esc two times quickly, or select **Stop** (⌘.).
- Ask in [Discussions](https://github.com/jvermaa/Lara/discussions) or [open an issue](https://github.com/jvermaa/Lara/issues/new/choose). Give your Mac model, memory, macOS version, tier and log lines. Remove private data first.
