# Installation

This page tells you how to build Lara from source. There is no notarized download yet.

## Requirements

- **Mac:** Apple Silicon, macOS 15+ (tested on 27.2)
- **RAM:** 32 GB (full tier). Lite tier: less (not measured).
- **Disk:** 30 GB free (full) or 6 GB free (lite)
- **Tools:** Swift 6 (`xcode-select --install`), CMake (`brew install cmake`), Git, curl, Python 3

## 1. Get the code

Lara must be in `app/`, adjacent to `vendor/llama.cpp`.

```sh
mkdir lara && cd lara
git clone https://github.com/jvermaa/Lara.git app
git clone https://github.com/ggml-org/llama.cpp vendor/llama.cpp
```

## 2. Build llama-server

```sh
cmake -S vendor/llama.cpp -B vendor/llama.cpp/build \
  -DCMAKE_BUILD_TYPE=Release -DGGML_METAL=ON -DBUILD_SHARED_LIBS=ON
cmake --build vendor/llama.cpp/build --config Release --target llama-server -j
```

The binary must be in `vendor/llama.cpp/build/bin/llama-server`. If it does not start, use the tested commit: `git -C vendor/llama.cpp checkout 7b6f97f`

## 3. Download the models

```sh
cd app
scripts/download_models.sh          # full and lite, 25 GB
scripts/download_models.sh --lite   # lite only, 2.7 GB
```

The speech model (460 MB) downloads at first launch ([[Models]]).

## 4. Build the app

```sh
scripts/build_app.sh
CONFIG=release scripts/build_app.sh
```

- **Sign with the same identity each time.** Ad hoc builds ask for all permissions again after each build. A free Apple Development certificate from Xcode is sufficient.
- **Identity:** `SIGN_IDENTITY` (`-` gives ad hoc), then `scripts/signing-identity.local`, then the first "Apple Development" identity in the keychain, then ad hoc.
- **Below a `*.app` folder**, macOS blocks Automation. Thus the script installs `/Applications/Lara.app`, with `build/Vector.app` as a link.

## 5. Start Lara

1. Open `build/Vector.app`.
2. Click **Run setup**.
3. Grant each permission ([[Permissions]]).
4. Wait until the menu shows that Lara is ready (first launch: about 35 s).
5. Hold **Right Option**, say "open Safari", and release.

For the `vector` command, see [[CLI]].

## Update

In `lara/`, do `git -C app pull`, then `cd app && scripts/build_app.sh`. If the model list changes, start `scripts/download_models.sh` again.

## Uninstall

```sh
pkill -f Vector.app/Contents/MacOS/Vector
tccutil reset All app.vector.Vector
rm -rf ~/Library/Application\ Support/Vector
rm -rf ~/Library/Application\ Support/FluidAudio/Models/parakeet-tdt-0.6b-v3
rm -rf ~/.cache/huggingface/hub/models--lmstudio-community--Qwen3.6-35B-A3B-GGUF \
       ~/.cache/huggingface/hub/models--lmstudio-community--Qwen3.5-4B-GGUF
rm -rf /Applications/Lara.app   # if the script installed it
```

Then delete `lara/`.
