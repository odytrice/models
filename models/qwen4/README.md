# Qwen4

Qwen4 profiles for Ollama under the shared `odytrice/qwen4` model name. Tags
encode target GPU and size as `<gpu>-<size>`; the larger-context variants add
their context size as a suffix.

## Tags

| Tag | Role | Server KV type | `num_ctx` | `num_batch` | VRAM | Needles near full (strict) |
|---|---|---|---|---|---|---|
| `odytrice/qwen4:5090-35b` | **Default** | `q8_0` | 589824 (576K) | 128 | 31,060 MiB, 1.55 GB spare | 33/33 |
| `odytrice/qwen4:5090-35b-640k` | Max at q8_0 | `q8_0` | 655360 (640K) | 64 | 31,836 MiB, 0.77 GB spare | 22/22 |
| `odytrice/qwen4:5090-35b-1m` | Full 1M, opt-in | **`q4_0` (required)** | 1048576 (1M) | 64 | 31,376 MiB, 1.23 GB spare | 16/16 at 1048576; 3/11 in one run capped at 1,000,000 |

All three target the RTX 5090 (32 GB Blackwell), run every layer and the whole
KV cache on the GPU, turn speculative decoding off (`draft_num_predict 0`),
and assume the whole 5090 is free (display on the CPU's iGPU, so the card
idles at 0 MiB).

**Use the 576K tag by default.** The 640K tag is the most q8_0 context that
fits; it leaves under 0.8 GB, so anything else that allocates on the 5090 can
push it over. The 1M tag reaches native context only by quantizing the KV
cache to q4_0, and that has real costs (see
[1M trade-offs](#1m-5090-35b-1m-trade-offs)):

- Recall near full context is not reliable: one of three near-full fills
  missed a needle, mislabeled the codes after it and invented one.
- `OLLAMA_KV_CACHE_TYPE` is server-wide, so switching to q4_0 lowers cache
  precision for every model on the server. On a q8_0 server the 1M tag needs
  ~38 GB and spills to CPU or fails to load.
- A full fill takes ~15 min, and decode drops to ~34 tok/s at ~1M.

Only one model fits in VRAM at a time, so Ollama swaps between tags on demand
(~12 s load, plus the Engram warm-up described below).

There is no 4090 profile: the weights alone take 20.2 GB of VRAM.

## Upstream

| Size | Ollama source | Architecture | Modalities | Native context |
|---|---|---|---|---|
| 35B | `qwen4:latest` | `qwen4exp`: 35B MoE (256 experts, 8 routed + shared, ~3B active), 40 blocks + 1 MTP block, plus a ~20B-parameter Engram n-gram table. 56.4B total, Q4_K_M, 36 GB on disk | Text + Image in, text out | 1048576 |

Requires **Ollama 0.40.21+** (the model metadata says `requires 0.40.21`).

### Where the weights live

| Buffer | Size | Contents |
|---|---|---|
| `CUDA0` | 20,164 MiB | All 40 blocks + MTP block + output head + vision projector (42/42 layers offloaded) |
| `CPU_Mapped` | 13,428 MiB | `per_layer_token_embd.weight` only: the Engram/PLE trigram table, `[128 x 160,003,584]` Q5_0 |
| `CUDA_Host` | 273 MiB | `token_embd.weight` (input embeddings; llama.cpp keeps input lookups on the host) |

Ollama places the Engram table in system RAM on its own. Lookups are sparse
(a few hashed trigram rows per token), so it costs little speed once paged in, but it
needs ~14 GB of free system RAM.

### Why the KV cache costs what it does

30 of the 40 blocks are recurrent (fixed-size state, 63 MiB total regardless
of context). Only every fourth block (3, 7, … 39) is attention, with 2 KV heads
of dimension 256, plus a lightning indexer (K only) that picks the top 2,048
tokens each query attends to. Measured from the server log:

| KV type | Attention | Indexer | Total per token | 576K | 1M |
|---|---|---|---|---|---|
| q8_0 | 10.6 KiB | 2.7 KiB | 13.3 KiB | 7.7 GB | 13.6 GB |
| q5_0 | 6.9 KiB | 1.7 KiB | 8.6 KiB | 5.0 GB | 8.8 GB |
| q4_0 | 5.6 KiB | 1.4 KiB | 7.0 KiB | 4.1 GB | 7.2 GB |

The compute buffer also grows with context (~2.2 KiB per token), so at q8_0
each extra 64K of context costs **1,016 MiB** of VRAM (measured).

## Environment

```
set OLLAMA_KV_CACHE_TYPE=q8_0      # q4_0 for 5090-35b-1m
set OLLAMA_FLASH_ATTENTION=1

export OLLAMA_KV_CACHE_TYPE=q8_0   # q4_0 for 5090-35b-1m
export OLLAMA_FLASH_ATTENTION=1
```

Ollama 0.40.21 passes `OLLAMA_KV_CACHE_TYPE` straight through to its bundled
llama-server, which accepts `f16, bf16, f8_e4m3, q8_0, q5_1, q5_0, q4_1,
iq4_nl, q4_0` even though Ollama only documents `f16 / q8_0 / q4_0`. `q5_0`
was verified to load. There is no q6 cache type.

## Context Size

Measured on xeon-ai (RTX 5090 32,607 MiB, display on the CPU's iGPU so the
5090 starts at 0 MiB), q8_0 KV, all 42 layers on the GPU:

| `num_ctx` | `num_batch` | VRAM (`nvidia-smi`) | Spare | Verdict |
|---|---|---|---|---|
| 524,288 (512K) | 128 | 30,044 MiB | 2.56 GB | previous default |
| **589,824 (576K)** | **128** | **31,060 MiB** | **1.55 GB** | **default** |
| **655,360 (640K)** | **64** | **31,808–31,836 MiB** | **0.77 GB** | **max** |
| 655,360 (640K) | 128 | 32,076 MiB | 0.53 GB | too tight |
| ~688,000 (672K) | 64 | ~32,300 MiB (est.) | ~0.3 GB | does not fit safely |

At stock settings (batch 512, MTP drafting on) even 512K does not fit on the
GPU and Ollama spills layers to CPU (54% GPU, ~100 tok/s).

### Batch size does not limit prefill

Same 576K tag, warm model, two ~120K-token prompts per batch size (the second
run is further into the Engram warm-up, so compare within a column):

| `num_batch` | Run 1 | Run 2 |
|---|---|---|
| 128 | 1,287 tok/s | 1,742 tok/s |
| 64 | 1,317 tok/s | 1,765 tok/s |
| 32 | 1,261 tok/s | 1,519 tok/s (-13%) |

Batch 64 costs nothing and frees ~270 MiB of compute buffer, which is what
makes 640K fit. Batch 32 starts to cost prefill speed.

### Validation

Load success is not proof of stability (see the Inkling 2 notes), so every
profile was fill-tested with GPU telemetry and a needle-in-a-haystack check:
random dictionary text with secret codes inserted at fixed depths, then one
question asking for every code. Scoring is strict: a needle counts only if
its code is reported under the right vault number.

| Profile | Prompt tokens | Fill time | Needles (strict) | Decode at that depth | VRAM | GPU peak |
|---|---|---|---|---|---|---|
| 512K (q8_0, previous default) | 490,900 (94%) | 5.9 min | 5/5 (5–95%) | 60 tok/s | flat 30,062 MiB | 58 °C |
| `5090-35b` 576K, 3 seeds | 551,260–555,824 (94%) | 6.5 min each | **33/33** (11 per seed, 1–99%) | 52–55 tok/s | flat 31,060 MiB | — |
| `5090-35b-640k`, 2 seeds | 616,005–616,481 (94%) | 8.0 min each | **22/22** (11 per seed, 1–99%) | 48–51 tok/s | flat 31,836 MiB | 61 °C |
| `5090-35b-1m` (q4_0), seed 11 | 986,783 (94%) | 14.1 min | 5/5 (5–95%) | 34.5 tok/s | flat 31,376 MiB | 72 °C |
| `5090-35b-1m` (q4_0), seed 23 | 1,009,870 (96%) | 14.6 min | 11/11 (1–99%) | 34.2 tok/s | flat 31,376 MiB | 73 °C |
| 1M q4_0 capped at 1,000,000, seed 31 | 953,484 (95%) | 13.3 min | **3/11**: 20% missed, later codes shifted one vault, vault 99 invented | 36.2 tok/s | flat 30,942 MiB | — |

Needle retrieval is the easy case; multi-hop reasoning over a full window is
untested.

### 1M (`5090-35b-1m`): trade-offs

The 1M tag fits only with `OLLAMA_KV_CACHE_TYPE=q4_0` on the server:

| Item | Size |
|---|---|
| Weights | 20,164 MiB |
| KV cache (q4_0, 1,048,576 cells) | 5,760 + 1,440 MiB |
| Compute buffer (batch 64) | 2,252 MiB |
| Vision compute | 248 MiB |
| **Total (`nvidia-smi`)** | **31,376 MiB, 1.23 GB spare** |

It passed two near-full fills, but a third went wrong (see Validation): it
missed the 20% needle, shifted every later code onto the wrong vault, and
invented a code for vault 99. That run used `num_ctx 1,000,000`, which
changes only how many cells are allocated, not how attention works, so the
failure is attributed to q4_0 KV near full context rather than to the cap.
That attribution is reasoning, not a controlled test: the 1,048,576 build
itself is 2 for 2 (16/16 needles), and the bad run was on its 1,000,000-cell
neighbor.
Recall at 1M is usually right but not dependable. The q8_0 tags passed all 55
needles.

The published tag was rebuilt on 2026-12-06 with the same parameters as the
build that passed (registry params verified: `num_ctx 1048576`, `num_batch
64`), but has not been loaded since, because the server is on q8_0. Load-check
it (~31,376 MiB) the next time the server is switched to q4_0.

Because the KV type is server-wide, running the 1M tag means switching the
whole server to q4_0 (and restarting Ollama). The 576K/640K tags still load
on a q4_0 server (with smaller q4_0 caches), but every model on the server
then runs at the lower cache precision.

Other routes to 1M were rejected:

| Option | Result |
|---|---|
| q8_0 KV, all on GPU | ~38 GB, does not fit |
| q8_0 KV, layers on CPU | `num_gpu` offloads whole layers from block 0, so blocks 3 and 7 and their 1M-token caches would land in system RAM: long-context prefill and decode on CPU |
| q5_0 KV, batch 64 | ~33.2 GB, 0.6 GB over |

## Performance

Measured on xeon-ai (Ollama 0.40.21) with `5090-35b-1m` on a q4_0 server
(batch 64, draft off), thinking off, median of 3 runs, unique prefix per prompt to defeat
prefix caching. Short-context numbers carry over to the q8_0 tags (same weights,
same draft-off decode). Stock
column: `qwen4:latest` at `num_ctx 49152`, batch 512, q8_0, drafting on.
Near-full fills of the current tags are in the Validation table above.

| Test | Stock | `5090-35b-1m` |
|---|---|---|
| Prefill ~2K, right after load | 709 tok/s | 628 tok/s |
| Prefill ~30K, right after load | 1,058 tok/s | 929 tok/s |
| Prefill ~30K, warm | — | 1,840–2,240 tok/s (random words), 2,510–2,600 (real Markdown) |
| Prefill ~122K | — | 1,317 tok/s |
| Prefill ~1M (one fill, average) | — | 1,155 tok/s (14.6 min) |
| Decode, prose | 114–134 tok/s | 167 tok/s |
| Decode, code | 154–178 tok/s | 167 tok/s |
| Decode after a 32K prompt | 107–145 tok/s | 147 tok/s |
| Decode at ~1M context | — | 34 tok/s |
| Reasoning question, thinking on | 750 tok, 3.5 s | 734–791 tok, 4.4–4.7 s (correct) |
| Load (file cache warm) | 10.6 s | 11.6 s |

**Prefill warms up after every load.** For the first few minutes after a
model load, prefill runs at ~650–1,000 tok/s while the 13.4 GB Engram table
pages into RAM; it then settles at ~2,000–2,600 tok/s at 30K. Set a long
`OLLAMA_KEEP_ALIVE` on the server so the model is not reloaded between
sessions. The first prompt after a cold boot is far slower (~1 tok/s) while
the table is read from disk.

### Multi-turn prefix reuse

Follow-up turns only process new tokens, as long as the thinking level stays
the same. Four-turn `/api/chat` conversation opened with a 60K-token document:

| Turn | Same thinking level throughout | Thinking switched low → off → low |
|---|---|---|
| 1 (60K, new) | 23.0 s prefill | 23.1 s |
| 2 (+~200 tokens) | 0.1 s | 0.1 s |
| 3 (+4.3K tool output) | 1.5 s | **25.6 s, full reprocess** |
| 4 (+~100 tokens) | 0.1 s | 1.5 s |

Changing the thinking level mid-conversation re-renders earlier turns, and the
recurrent layers cannot rewind to the point of divergence, so the whole
conversation is reprocessed. In OpenCode, switching reasoning variants inside
a long session costs one full re-prefill (~8 min at 640K).

### Speculative decoding (why it is off)

A/B on the stock tag at `num_ctx 49152`, MTP drafting on vs `draft_num_predict 0`:

| Workload | Draft on | Draft off | Winner |
|---|---|---|---|
| Prose essay | 114 tok/s | 166 tok/s | off +46% |
| Code (new module) | 154 tok/s | 191 tok/s | off +23% |
| JSON / structured | 219 tok/s | 200 tok/s | on +9% |
| Copy-edit a supplied passage | 305 tok/s | 214 tok/s | on +43% |
| Decode after a 32K prompt | 107 tok/s | 156 tok/s | off +46% |

Drafting only pays on near-verbatim output, and it adds ~2.5 KiB/token of f16
cache plus ~1 GB of compute buffer, so both profiles turn it off.

## Sampling

The profiles inherit the source defaults (`temperature 1`, `top_k 20`,
`top_p 0.95`, `min_p 0`, `presence_penalty 0`, `repeat_penalty 1`). Thinking
levels are `false`, `low`, `medium`, `high` (default), `xhigh`, `max`; the
default is verbose (573 thinking tokens to say hello), so pass `"think":
false` or a low level for quick tasks.

## Notes

- `ollama ps` under-reports the footprint (23.5 GB for the 576K tag vs
  31.1 GB in `nvidia-smi`); use `nvidia-smi` or the `buffer size` lines in the
  server log.
- Parallel requests do not add throughput on a single 5090, and a second
  conversation evicts the first one's prefix cache.
- The MTP draft head is still part of the built tag (inherited from the
  source); `draft_num_predict 0` only stops it being used.
