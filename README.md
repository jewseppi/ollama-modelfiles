# ollama-modelfiles

Ollama Modelfiles tuned for AMD RX 6800 XT GPUs (ROCm). Two models covering different
use cases at context sizes that fit comfortably within the VRAM budget.

## Hardware

- 2× AMD RX 6800 XT (16 GB VRAM each, 32 GB total)
- ROCm 6.x

## Models

### `qwen3.6-35b-128k.Modelfile` — Qwen 3.6 35B at 128 K context

```
ollama create qwen3.6-35b-128k -f qwen3.6-35b-128k.Modelfile
ollama run qwen3.6-35b-128k
```

Base: `qwen3.6:35b-a3b-q8_0` (MoE, ~3B active params, 8-bit)

Key parameters and why:

| Param | Value | Reason |
|-------|-------|--------|
| `num_ctx` | 131072 | Full 128K budget; keeps VRAM usage predictable on 32 GB |
| `temperature` | 1.0 | Qwen 3.6 ships calibrated at 1.0; don't lower it |
| `top_k` | 20 | Tight vocabulary focus; better than default 40 for instruction tasks |
| `top_p` | 0.95 | Pairs with top_k=20 |
| `min_p` | 0 | Disabled — top_k already handles tail cutoff |
| `presence_penalty` | 1.5 | Reduces repetition loops common in long-context MoE outputs |
| `repeat_penalty` | 1 | Disabled — presence_penalty does the job; stacking both causes artifacts |

VRAM at 128K with `q8_0`: leaves ~3 GB headroom. If you see OOM at full context,
drop `num_ctx` to 98304 (96K).

---

### `qwen3-8b-32k.Modelfile` — Qwen3 8B at 32 K context

```
ollama create qwen3-8b-32k -f qwen3-8b-32k.Modelfile
ollama run qwen3-8b-32k
```

Base: `qwen3:8b`

Fast/cheap lane for intake, routing, and short-context tasks.

| Param | Value | Reason |
|-------|-------|--------|
| `num_ctx` | 32768 | Fits well within single-card VRAM; leaves room for parallel loads |
| `temperature` | 0.6 | Lower temp suits classification and structured output tasks |
| `top_k` | 20 | Same focused vocabulary as the 35B |
| `top_p` | 0.95 | Standard |
| `min_p` | 0 | Disabled |

## Notes

- Both files set `num_ctx` equal to the context window you tell your application to use.
  Mismatching them (app sends more tokens than `num_ctx`) silently truncates context on
  the Ollama side without an error.
- On ROCm, `ollama ps` shows actual VRAM and `CONTEXT` slot usage — use it to confirm
  the context window is allocated as expected after the first inference call.
- Hot-swapping between these two on a single machine: set `OLLAMA_MAX_LOADED_MODELS=1`
  in your Ollama environment so only one model occupies VRAM at a time.
