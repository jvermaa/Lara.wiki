# Models

This page tells you about the two local models: a language model that reads the screen, and a speech model.

## Tiers

Tier | Model | Vision | Download | Memory
--- | --- | --- | --- | ---
**Full** (default) | Qwen3.6-35B-A3B Q4_K_M | Yes | 21.2 + 0.9 GB | 32 GB Mac (about 23 GB used)
**Lite** | Qwen3.5-4B Q4_K_M | No | 2.7 GB | Less (not measured)

- Select the tier in **Model → Qwen3.6 35B (best)** or **Lite (Qwen3.5 4B, faster)**. `VECTOR_TIER=full` or `lite` overrides the menu.
- Vision grounding (screenshots) is full tier only.

## Files

`scripts/download_models.sh` downloads the files and compares each with a pinned SHA-256.

- `Qwen3.6-35B-A3B-Q4_K_M.gguf` ([source](https://huggingface.co/lmstudio-community/Qwen3.6-35B-A3B-GGUF)) and `Qwen3.5-4B-Q4_K_M.gguf` ([source](https://huggingface.co/lmstudio-community/Qwen3.5-4B-GGUF)) go to `~/.cache/huggingface/hub`.
- `mmproj-Qwen3.6-35B-A3B-BF16.gguf` goes to `app/models/`.

```sh
scripts/download_models.sh                 # full and lite
scripts/download_models.sh --lite
scripts/download_models.sh --verify-only   # no download
scripts/download_models.sh --with-voice
```

- Lara looks only in `~/.cache/huggingface/hub`. For a different folder, set `VECTOR_MODEL`.
- The script does not change a file with an incorrect checksum.
- If you set `VECTOR_MODELS_DIR`, set `VECTOR_MMPROJ` too.
- **Other GGUF:** `VECTOR_MODEL=/path/to/model.gguf`. Other models can select worse actions.

## The model server

Lara starts one `llama-server`:

```
llama-server -m <model.gguf> [--mmproj <projector.gguf>]
  -c 16384 -ngl 999 -np 1
  --host 127.0.0.1 --port 8791
  --no-context-shift --cache-ram 1024 --ctx-checkpoints 8
  --no-webui --reasoning off --jinja
```

- Lara rejects all hosts other than 127.0.0.1.
- If a server with the same model is on the port, Lara uses it.
- If the server stops, Lara starts it again, a maximum of 5 times.
- Log: `app/logs/llama-server.log`. Pid: `app/tmp/llama-server.pid`.
- `vector serve` starts the server. `vector stop --server` stops it.

## Speech model

- **Model:** [Parakeet TDT 0.6B v3 (Core ML)](https://huggingface.co/FluidInference/parakeet-tdt-0.6b-v3-coreml), about 460 MB, CC-BY-4.0.
- **Download:** FluidAudio downloads it one time into `~/Library/Application Support/FluidAudio/Models/parakeet-tdt-0.6b-v3`. Then it operates offline. `VECTOR_VOICE_NO_DOWNLOAD=1` blocks the download.
- **Load:** 30 seconds or more the first time, then less than a second.
- **Speed:** about 83 ms for each command (median). Word accuracy 0.991 on synthesized speech (not measured on real voices).

## Licenses

- Qwen3.6-35B-A3B, Qwen3.5-4B: Apache-2.0 (Qwen team, Alibaba Cloud). GGUF by lmstudio-community.
- llama.cpp: MIT, the ggml authors.
- Parakeet TDT 0.6B v3: CC-BY-4.0, NVIDIA. If you redistribute it, keep the attribution.
- FluidAudio: Apache-2.0.
