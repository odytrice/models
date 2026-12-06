# Qwen4

Qwen4 profiles for Ollama under the shared `odytrice/qwen4` model name. Tags
encode target GPU and size as `<gpu>-<size>`; the max variant adds its context
size as a suffix.

## Tags

| Tag | Role | GPU | `num_ctx` | `num_batch` | VRAM | Speculative decoding |
|---|---|---|---|---|---|---|
| `odytrice/qwen4:5090-35b` | **Default** | RTX 5090 (32 GB Blackwell) | 589824 (576K) | 128 | 31,060 MiB, 1.55 GB spare | off (`draft_num_predict 0`) |
| `odytrice/qwen4:5090-35b-640k` | Max | RTX 5090 (32 GB Blackwell) | 655360 (640K) | 64 | 31,836 MiB, 0.77 GB spare | off (`draft_num_predict 0`) |

Both tags need `OLLAMA_KV_CACHE_TYPE=q8_0` on the server and assume the whole
5090 is free (display on the CPU's iGPU, so the card idles at 0 MiB). **Use the
576K tag by default.** The 640K tag is the most q8_0 context that fits; it
leaves under 0.8 GB, so anything else that allocates on the 5090 can push it
over. Switch to it only when a single context genuinely needs the extra 64K.

Only one model fits in VRAM at a time, so Ollama swaps between the two tags
on demand (~12 s load, plus the Engram warm-up described below).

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
set OLLAMA_KV_CACHE_TYPE=q8_0
set OLLAMA_FLASH_ATTENTION=1

export OLLAMA_KV_CACHE_TYPE=q8_0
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

Needle retrieval is the easy case; multi-hop reasoning over a full window is
untested.

### 1M at q4_0 KV: tested and retired

A 1M profile (`num_ctx` 1,048,576, later 1,000,000) fits only with
`OLLAMA_KV_CACHE_TYPE=q4_0` (31,376 MiB at batch 64; ~38 GB at q8_0). It
passed two near-full fills (5/5 at 987K, 11/11 at 1.01M), but a third run at
953K missed the 20% needle, shifted every later code onto the wrong vault and
invented a code for vault 99 (3/11 strict). Recall near 1M at q4_0 is good
but not reliable, and the q4_0 setting is server-wide, so it would also
degrade every other model. It was dropped in favor of q8_0 at 576K/640K.
Other routes to 1M were also rejected:

| Option | Result |
|---|---|
| q8_0 KV, all on GPU | ~38 GB, does not fit |
| q8_0 KV, layers on CPU | `num_gpu` offloads whole layers from block 0, so blocks 3 and 7 and their 1M-token caches would land in system RAM: long-context prefill and decode on CPU |
| q5_0 KV, batch 64 | ~33.2 GB, 0.6 GB over |

## Performance

Measured on xeon-ai (Ollama 0.40.21) with the retired 1M q4_0 build (batch 64,
draft off), thinking off, median of 3 runs, unique prefix per prompt to defeat
prefix caching. Short-context numbers carry over to both current tags (same
weights, same draft-off decode); the ~1M rows are for reference. Stock
column: `qwen4:latest` at `num_ctx 49152`, batch 512, q8_0, drafting on.
Near-full fills of the current tags are in the Validation table above.

| Test | Stock | Tuned (1M q4_0 build) |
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
