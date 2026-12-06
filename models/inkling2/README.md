# Inkling 2

Inkling 2 profiles for Ollama under the shared `odytrice/inkling2` model name.
Tags encode target GPU and size as `<gpu>-<size>`; upstream sizes are named
(`mini`) rather than counted, so the size slot carries the name.

## Tags

| Tag | GPU | Quantization | `num_ctx` | `num_batch` | Speculative decoding |
|---|---|---|---|---|---|
| `odytrice/inkling2:5090-mini` | RTX 5090 (32 GB Blackwell) | Ollama IQ4_NL (~19 GB) | 524288 | 128 | off (`draft_num_predict 0`) |

Only a 5090 profile is published. The 512K target needs ~29 GB resident, and
there is no smaller-context 4090 profile yet.

## Upstream

| Size | Ollama source | Architecture | Modalities | Native context |
|---|---|---|---|---|
| mini | `inkling-2-mini:latest` | `inkling2_loop`: 26.1B MoE (`128x1.8B`, 8 active), 24 blocks, hidden 2304, layers 6–17 looped 3× | Text + Image in, text out | 1048576 |

Requires **Ollama 0.40.21+**. A 0.40.18 server fails at load with
`check_tensor_dims: tensor 'joint_proj.weight' has wrong shape; expected 2816,
768, got 5120, 768` even though the model metadata says `requires 0.40.18`.
If the client is newer than the server (`ollama --version` prints a
`Warning: client version is ...` line), restart the server.

The source also carries a 368M `dflash` draft model for speculative decoding
(`draft_num_predict 4` upstream). This profile switches it off — see below.

### Why the KV cache costs what it does

20 of the 24 attention layers are sliding-window (1024 tokens) and cost almost
nothing. The other 4 (layers 5, 11, 17, 23) attend globally, but layers 11 and
17 sit inside the 3× loop, so llama.cpp allocates **8 global KV caches**:

```
8 caches x 8 KV heads x 128 head_dim x 2 (K+V) at q8_0  =  17 KiB/token
512K context                                            =  8.5 GB
1M context                                              = 17.0 GB
```

All long-range recall goes through those 8 caches, so this card keeps
`q8_0` KV rather than trading cache precision for more context.

## Environment

Always set these on the Ollama server:

```
set OLLAMA_KV_CACHE_TYPE=q8_0
set OLLAMA_FLASH_ATTENTION=1

export OLLAMA_KV_CACHE_TYPE=q8_0
export OLLAMA_FLASH_ATTENTION=1
```

## Context Size

The 5090 profile runs **512K at q8_0 KV**. Three Modelfile settings make that
fit, each measured on a 5090 (32,607 MiB, Windows desktop holding ~1.1–1.7 GB):

| Setting | Why |
|---|---|
| `num_ctx 524288` | 8.5 GB of q8_0 KV cache. |
| `num_batch 128` | The compute buffer scales with batch × context: 3,744 MiB at batch 512 vs 2,469 MiB at batch 128 (512K). |
| `draft_num_predict 0` | Stops the dflash draft model loading. It costs 0.7 GB of weights + ~0.8 GB compute + its own **f16** KV cache (4 KiB/token, ignores `OLLAMA_KV_CACHE_TYPE`) — ~3 GB at 512K. |

Configurations tried at 512K and why they were rejected:

| Context | Batch | Draft | Result |
|---|---|---|---|
| 512K | 512 | on | Over budget; llama-server dies with `0xc0000409` / `CUDA error: shared object initialization failed` (flaky — occasionally loads) |
| 512K | 512 | off | Loads, then crashes on the first request when the compute graph reallocates |
| 448K | 512 | off | Loads at 29.1 GB with a short prompt; HTTP 500 on a 32K prompt |
| 512K | 256 | off | 29.8 GB, 32K prompts fine (2,790 tok/s prefill), but **the host hard-froze** ~4 min into a ~490K-token fill (at ~279K tokens). Root cause not established |
| **512K** | **128** | **off** | **29.35 GB at load, flat 29,992 MiB through a 473K-token fill. Chosen** |

Load success is not proof of stability here: two of the failures loaded fine
and only broke once a real prompt arrived. The chosen profile was validated
with a near-full fill (473,406 prompt tokens, 10.2 min, then 66 tok/s decode)
while logging GPU telemetry every 2 s: peak 80 °C, peak 542 W (mostly at the
power cap), VRAM unchanged throughout.

For comparison, at stock settings (batch 512, draft on) the ceiling is
**384K** (loads 100% GPU, 219 tok/s on a short prompt; not fill-tested).

`ollama ps` under-reports this architecture's footprint (it showed 2–4 GB for
the base tag and ~20 GB for this profile). Use `nvidia-smi` or the
`llama_kv_cache` / `compute buffer` lines in the server log instead.

## Performance

Measured on xeon-ai (RTX 5090, Windows, Ollama 0.40.21), thinking off,
median of 3 runs, unique prefix per prompt to defeat prefix caching. The
profile column uses only the Modelfile parameters (no per-request options);
the stock column is `inkling-2-mini:latest` at `num_ctx 49152`, batch 512,
draft on.

| Test | Stock | `5090-mini` profile |
|---|---|---|
| Prefill ~2K tokens | 5,397 tok/s | 2,097 tok/s |
| Prefill ~8K | 5,445 tok/s | 2,245 tok/s |
| Prefill ~32K | 4,451 tok/s | 2,101 tok/s |
| Prefill ~126K | — | 1,542 tok/s |
| Prefill ~473K (one fill, average) | — | 774 tok/s (10.2 min) |
| Decode, prose | 120–124 tok/s | 140 tok/s |
| Decode, code | 155–175 tok/s | 141 tok/s |
| Decode after a 32K prompt | 111–122 tok/s | 130 tok/s |
| Decode at ~473K context | — | 66 tok/s |
| Reasoning question, thinking on | 1,007–1,335 tok, 5.4–6.4 s | 787–1,377 tok, 5.8–10.0 s |
| Load (file cache warm) | 5.1 s | 3.8 s |

The trade is **prefill speed for context**: batch 128 roughly halves prompt
processing (batch 256 was ~2,790 tok/s at 32K). Prefill also slows as the
context fills, because each chunk attends to everything before it. Decode is
flat at ~140 tok/s regardless of content once drafting is off.

### Speculative decoding (why it is off)

A/B on the stock tag at `num_ctx 49152`, draft on vs `draft_num_predict 0`:

| Workload | Draft on | Draft off | Winner |
|---|---|---|---|
| Prose essay | 124 tok/s | 142 tok/s | off +14% |
| Code (new module) | 155 tok/s | 141 tok/s | on +9% |
| JSON / structured | 161 tok/s | 141 tok/s | on +14% |
| Copy-edit a supplied passage | 193 tok/s | 141 tok/s | on +37% |
| Decode after a 32K prompt | 111 tok/s | 128 tok/s | off +15% |

Drafting only pays on predictable output (verbatim edits, repetitive JSON).
On open-ended text and long contexts, rejected drafts cost more than they
save — verifying several tokens on an MoE pulls in several expert sets. At
512K it also does not fit, so the choice is forced; for a shorter-context,
edit-heavy profile it would be worth re-enabling.

## Sampling

The profile inherits the source defaults (`temperature 1`, `top_k 50`,
`top_p 1`, `min_p 0`). Thinking is on by default (levels `none`, `minimal`,
`low`, `medium`, `high` (default), `xhigh`, `max`) and is verbose — it spent
~330 tokens deciding on a five-word greeting — so pass `"think": false` or a
low level for quick tasks.

## Notes

- First prompt after a cold boot is slow (~1 tok/s prefill) while the weights
  page in from disk; it is normal from the second request on.
- Parallel requests did not add throughput on xeon-ai's single 5090: four
  concurrent requests were served one after another.
- The draft model blob is still part of the built tag (it is inherited from
  the source); `draft_num_predict 0` only stops it loading.
