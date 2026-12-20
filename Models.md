# Models

Lara uses two local models: a language model that reads the screen and picks actions, and a speech model that turns
your voice into text. Neither is stored in the repository.

## Tiers

| Tier | Language model | Vision | Download | Memory | Status |
| --- | --- | --- | --- | --- | --- |
| **Full** (default) | Qwen3.6-35B-A3B, Q4_K_M (mixture of experts, about 3B active) | Yes, with the BF16 projector | 21.2 GB + 0.9 GB | 32 GB Mac; about 23 GB wired while loaded | Measured |
| **Lite** | Qwen3.5-4B, Q4_K_M | No | 2.7 GB | Much less | Configured, not yet measured |

Choose the tier from the menu bar (**Model → Qwen3.6 35B** or **Lite**). The app remembers the choice. On the command
line, or to override the app's saved choice, set `VECTOR_TIER=full` or `VECTOR_TIER=lite`.

Vision grounding, the fallback that finds a control in a screenshot when the accessibility tree has nothing usable,
needs the full tier's projector. Without it Lara still has the accessibility tree and on-device text recognition.

## Files

`scripts/download_models.sh` downloads these files and checks each one against a pinned size and SHA-256:

| File | Source | Bytes | Stored in |
| --- | --- | --- | --- |
| `Qwen3.6-35B-A3B-Q4_K_M.gguf` | [lmstudio-community/Qwen3.6-35B-A3B-GGUF](https://huggingface.co/lmstudio-community/Qwen3.6-35B-A3B-GGUF) | 21,166,757,728 | Hugging Face cache |
| `mmproj-Qwen3.6-35B-A3B-BF16.gguf` | same repository | 902,822,016 | `app/models/` |
| `Qwen3.5-4B-Q4_K_M.gguf` | [lmstudio-community/Qwen3.5-4B-GGUF](https://huggingface.co/lmstudio-community/Qwen3.5-4B-GGUF) | 2,707,513,696 | Hugging Face cache |

The Hugging Face cache is `~/.cache/huggingface/hub` (the script honours `HF_HUB_CACHE` and `HF_HOME`, but Lara itself
looks only in `~/.cache/huggingface/hub`, so set `VECTOR_MODEL` if you keep the cache elsewhere). If a file you
already have does not match its checksum, the script leaves it alone and reports it.

```sh
scripts/download_models.sh                 # full and lite
scripts/download_models.sh --lite          # lite only
scripts/download_models.sh --verify-only   # check what is on disk; download nothing; exit 1 on any problem
scripts/download_models.sh --with-voice    # also report whether the speech model is present
```

`VECTOR_MODELS_DIR` changes where the projector goes. If you move it, set `VECTOR_MMPROJ` to match.

### Using another GGUF

Set `VECTOR_MODEL=/path/to/model.gguf`. Lara's prompt and examples are tuned for the Qwen models above, and the reply
format is enforced by a grammar, so other instruction-tuned models may load but choose worse actions. Results with
other models are welcome as issues.

## The model server

Lara starts `llama-server` itself and keeps one copy running. The launch command is:

```
llama-server -m <model.gguf> [--mmproj <projector.gguf>]
  -c 16384 -ngl 999 -np 1
  --host 127.0.0.1 --port 8791
  --no-context-shift --cache-ram 1024 --ctx-checkpoints 8
  --no-webui --reasoning off --jinja
```

| Flag | Why |
| --- | --- |
| `--mmproj` | Only for the full tier, and only when the projector file exists. Enables vision grounding. |
| `-c 16384` | The context window. Lara resets the conversation near 15,000 tokens (`VECTOR_CTX`, `VECTOR_RESET_AT`). |
| `-ngl 999` | Every layer on the GPU through Metal. |
| `-np 1` | One slot, so the prompt cache belongs to Lara's session. |
| `--host 127.0.0.1` | Loopback only. Lara refuses any other host. |
| `--no-context-shift` | Never drop old tokens silently; Lara resets the session itself. |
| `--cache-ram 1024`, `--ctx-checkpoints 8` | A small host-side prompt cache, so another request on the slot does not force a full re-read, with a cap that keeps the server's memory from growing by gigabytes. |
| `--reasoning off` | No thinking tokens; Lara needs one short JSON action per turn. |
| `--jinja` | The model's own chat template, needed for image requests. |

Behaviour worth knowing:

- If a healthy server already answers on the port with the same model, Lara uses it instead of loading a second copy.
  If it holds a different model, Lara stops with an error that names both.
- If the server dies, Lara restarts it, up to 5 times.
- The server log is `app/logs/llama-server.log` (kept to about 20 MB, with one previous copy) and its process id is in
  `app/tmp/llama-server.pid`.
- `vector serve` starts the server and waits until it is healthy; `vector stop --server` stops a server that `vector`
  started.

## Speech model

| Model | Source | Size | Licence |
| --- | --- | --- | --- |
| Parakeet TDT 0.6B v3 (Core ML) | [FluidInference/parakeet-tdt-0.6b-v3-coreml](https://huggingface.co/FluidInference/parakeet-tdt-0.6b-v3-coreml), converted from [nvidia/parakeet-tdt-0.6b-v3](https://huggingface.co/nvidia/parakeet-tdt-0.6b-v3) | about 460 MB | CC-BY-4.0 |

FluidAudio downloads it on first use into `~/Library/Application Support/FluidAudio/Models/parakeet-tdt-0.6b-v3`, then
works offline. The first load compiles it for your Mac's Neural Engine, which can take 30 seconds or more; later loads
take under a second. Set `VECTOR_VOICE_NO_DOWNLOAD=1` to forbid the download.

On the test Mac, transcription took about 83 ms per command (median), and word accuracy on synthesized speech was
0.991. It has not yet been measured on real voices.

## Licences

- Qwen3.6-35B-A3B and Qwen3.5-4B: Apache-2.0 (Qwen team, Alibaba Cloud). GGUF conversions by lmstudio-community.
- llama.cpp: MIT, copyright the ggml authors.
- Parakeet TDT 0.6B v3: CC-BY-4.0, NVIDIA. If you redistribute it, keep the attribution.
- FluidAudio: Apache-2.0.
