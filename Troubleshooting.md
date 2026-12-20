# Troubleshooting

Start with the logs: **Open logs** (⌘L) in the menu opens `app/logs/`. `app.log` is the app, `llama-server.log` is the
model server, and `guard.jsonl` shows every safety decision. `vector status` tells you whether the model server
answers.

## The model server

**`no llama-server binary at …`**
llama.cpp is not built where Lara looks: `vendor/llama.cpp/build/bin/llama-server`, next to the `app/` folder. Build it
as in [[Installation]], or set `VECTOR_SERVER_BIN` to the binary.

**`model not found: …`**
Lara looks for the GGUF in `~/.cache/huggingface/hub`. Run `scripts/download_models.sh --verify-only` to see what is
there. If your Hugging Face cache is elsewhere (`HF_HOME`, `HF_HUB_CACHE`), set `VECTOR_MODEL` to the file.

**`llama-server exited while loading; see …/llama-server.log`**
Read the end of `app/logs/llama-server.log`. The usual causes:
- not enough memory for the full tier: close large apps, or switch to **Model → Lite**;
- an unknown flag such as `--reasoning` or `--ctx-checkpoints`: your llama.cpp is too old or too new; check out the
  tested commit `7b6f97f` and rebuild;
- a damaged model file: run `scripts/download_models.sh --verify-only`.

**`port 8791 already serves A, wanted B; stop that server first`**
Another llama-server, perhaps one you started by hand or a Lara instance on the other tier, holds the port with a
different model. Stop it (`vector stop --server` if `vector` started it), or set `VECTOR_PORT` to another port.

**`llama-server not healthy after 300 s`**
Loading took too long, usually because the Mac is swapping. Free memory or use the lite tier.

**Lara is slow after a while**
`app.log` counts cache misses for each command ("cache misses N"). A cache miss means the server re-read the whole prompt. It is expected after
a model server restart and after a session reset near the context limit, and should be rare otherwise.

## Permissions

**A permission is on in System Settings, but Lara says it is missing.**
The grant belongs to an older signature. This happens when the app was signed ad hoc or with another identity. Remove
Lara from that list with the minus button, rebuild with your usual identity (see [[Installation]]), open Lara and
grant it again. `tccutil reset All app.vector.Vector` resets everything.

**Lara asks for every permission again after each rebuild.**
The build was signed ad hoc. Create a free Apple Development certificate in Xcode, or put your identity in
`scripts/signing-identity.local`.

**Automation fails with error -1743, and no dialog appears.**
macOS refuses Automation requests from an app below a folder whose name ends in `.app` (some home folders do).
`scripts/build_app.sh` installs the bundle to `/Users/Shared/Vector/Vector.app` in that case; open it from there, or
through the `build/Vector.app` link. If you already denied a request, reset it:
`tccutil reset AppleEvents app.vector.Vector`.

**Screen Recording asks again.**
macOS asks you to confirm screen recording access from time to time. Click Allow.

**From the terminal, `vector screen` says it cannot read the screen.**
Permissions for `vector` belong to your terminal app. Grant Accessibility to Terminal (or iTerm, …).

## Voice

**The first voice command takes a long time.**
The first time the speech model loads, Core ML compiles it for your Mac. That took 27 to 46 seconds on the test Mac.
Later loads take under a second.

**Nothing happens when I hold right Option.**
Check Input Monitoring and Microphone in [[Permissions]]. Make sure Lara is not paused (menu → **Pause**). If another
app uses right Option, choose a different key with `VECTOR_PTT_KEY` (see [[Configuration]]).

**Lara speaks over itself, or hears itself.**
Lara ignores recordings that overlap its own speech. To turn spoken replies off, set `VECTOR_SPEAK=off`.

## Browsers

**Lara cannot read or click a web page.**
Turn on "Allow JavaScript from Apple Events":
- Safari: Settings → Advanced → "Show features for web developers", then Develop → "Allow JavaScript from Apple
  Events".
- Chrome: View → Developer → "Allow JavaScript from Apple Events".

Then allow Automation for that browser when asked.

## Building

**`only N MB free on the Data volume; refusing to build (need 1.5 GB)`**
`build_app.sh` refuses to start with less than 1.5 GB free. Free some space. `rm -rf .build .build-shared` removes old
build products.

**Swift version errors**
Lara needs Swift 6 (Xcode 16 or later). `swift --version` shows yours. With several Xcodes installed, pick one with
`sudo xcode-select -s /Applications/Xcode.app`.

## Lara did something wrong

- **It pressed the wrong control.** Note the command and the app, and open an issue with the matching part of
  `app.log`. Consider adding a scenario to `app/sim/` that reproduces it (see CONTRIBUTING.md).
- **It did something it should have refused or asked about.** That is a security bug. Report it privately, as
  [SECURITY.md](https://github.com/jvermaa/Lara/blob/main/SECURITY.md) explains.
- **It will not stop.** Press Esc twice quickly, or choose **Stop** (⌘.) in the menu. Quitting Lara stops it too.

## Still stuck

Ask in [Discussions](https://github.com/jvermaa/Lara/discussions) or [open an issue](https://github.com/jvermaa/Lara/issues/new/choose).
Include your Mac model, memory, macOS version, the tier, and the relevant log lines. Check the logs for anything private
before you paste them: they can contain screen text and commands.
