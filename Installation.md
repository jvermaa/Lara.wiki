# Installation

Lara is built from source for now. There is no notarized download yet.

## What you need

| | Full tier | Lite tier |
| --- | --- | --- |
| Mac | Apple silicon (M1 or later) | Apple silicon |
| Memory | 32 GB (the model leaves about 12% free on a 32 GB Mac) | Less; not yet measured |
| Disk | about 30 GB free (25 GB of models plus builds) | about 6 GB free |
| macOS | 15 or later (tested on 27.2 only) | same |
| Tools | Xcode command line tools with Swift 6, CMake, Git, curl, Python 3 | same |

Install the tools if you do not have them:

```sh
xcode-select --install
brew install cmake
```

## 1. Lay out the folders

Lara finds its model server, models, logs and scenario files relative to a folder named `app/`. Keep the checkout in
a folder with that name, and put llama.cpp next to it:

```
lara/
├── app/                    this repository
└── vendor/llama.cpp/       llama.cpp, built in place
```

```sh
mkdir lara && cd lara
git clone https://github.com/jvermaa/Lara.git app
git clone https://github.com/ggml-org/llama.cpp vendor/llama.cpp
```

If you need a different layout, set `VECTOR_SERVER_BIN`, `VECTOR_MMPROJ`, `VECTOR_LOGS` and `VECTOR_TMP` as described
in [[Configuration]].

## 2. Build llama-server

```sh
cmake -S vendor/llama.cpp -B vendor/llama.cpp/build \
  -DCMAKE_BUILD_TYPE=Release -DGGML_METAL=ON -DBUILD_SHARED_LIBS=ON
cmake --build vendor/llama.cpp/build --config Release --target llama-server -j
```

Lara has been tested with llama.cpp commit `7b6f97f` (17 December 2026). It needs a llama-server that accepts the flags
listed in [[Models]], including `--reasoning off`, `--cache-ram` and `--ctx-checkpoints`. If a newer llama.cpp fails to
start, check out that commit:

```sh
git -C vendor/llama.cpp checkout 7b6f97f
```

The binary must end up at `vendor/llama.cpp/build/bin/llama-server`.

## 3. Download the models

```sh
cd app
scripts/download_models.sh            # full and lite models, about 25 GB
scripts/download_models.sh --lite     # only the 4B lite model, about 2.7 GB
```

The script resumes partial downloads, checks free space first, and verifies every file against a pinned SHA-256. The
language models go into the Hugging Face cache (`~/.cache/huggingface/hub`), and the vision projector goes into
`app/models/`. To check what is already on disk without downloading anything:

```sh
scripts/download_models.sh --verify-only
```

The speech model (Parakeet, about 460 MB) is not fetched by this script. It downloads on first use, either the first
time the app starts or on `vector setup`, into `~/Library/Application Support/FluidAudio/Models/`. Details in
[[Models]].

## 4. Build the app

```sh
scripts/build_app.sh                  # debug build
CONFIG=release scripts/build_app.sh   # release build
```

This builds the `VectorApp` product into `.build-shared/`, assembles `build/Vector.app` and signs it. It picks the
signing identity in this order:

1. `SIGN_IDENTITY` in the environment (`SIGN_IDENTITY=-` forces ad hoc);
2. the first line of `scripts/signing-identity.local`, a git-ignored file you can create, for example
   `Apple Development: Your Name (TEAMID1234)`;
3. the first "Apple Development" identity in your keychain;
4. ad hoc.

Use the same identity every time. macOS ties each privacy grant to the bundle id and the signing identity, so an ad hoc
build asks for every permission again after each rebuild. A free Apple Development certificate from Xcode
(Settings → Accounts → Manage Certificates) is enough.

> **Home folder named `*.app`?** If your checkout sits below a folder whose name ends in `.app`, macOS refuses
> Automation requests without showing a dialog. The script detects this and installs the bundle to
> `/Users/Shared/Vector/Vector.app` instead (change it with `VECTOR_INSTALL_DIR`), with `build/Vector.app` as a link.

## 5. First launch

```sh
open build/Vector.app
```

Lara appears in the menu bar and opens its permissions window. Click **Run setup** to raise every permission prompt in
one go, then grant each one in System Settings. [[Permissions]] explains what each permission is for.

The first launch loads the language model and downloads and compiles the speech model; on the test Mac (M1 Pro) it
took about 35 seconds before Lara was ready. Later launches are faster. The HUD shows progress.

When the menu says Lara is ready, hold **right Option**, say "open Safari", and release.

## 6. Optional: the command line tool

```sh
swift build
.build/debug/vector setup          # same prompts as Run setup, for the terminal
.build/debug/vector run "What's on my calendar today?"
```

When you run `vector` from Terminal, macOS asks for permissions on behalf of Terminal, not Lara. See [[CLI]].

## Updating

```sh
git -C app pull
cd app && scripts/build_app.sh
```

If the model list changed, run `scripts/download_models.sh` again; it skips files that are already present and valid.

## Uninstalling

```sh
pkill -f Vector.app/Contents/MacOS/Vector
tccutil reset All app.vector.Vector
rm -rf ~/Library/Application\ Support/Vector
rm -rf ~/Library/Application\ Support/FluidAudio/Models/parakeet-tdt-0.6b-v3
rm -rf ~/.cache/huggingface/hub/models--lmstudio-community--Qwen3.6-35B-A3B-GGUF \
       ~/.cache/huggingface/hub/models--lmstudio-community--Qwen3.5-4B-GGUF
rm -rf /Users/Shared/Vector          # only if the build script installed there
```

Then delete the `lara/` folder.
