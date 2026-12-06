# Qwen4

Qwen4 profile for Ollama under the shared `odytrice/qwen4` model name. Tags
encode target GPU and size as `<gpu>-<size>`.

## Tags

| Tag | GPU | `num_ctx` | `num_batch` | Speculative decoding | VRAM (model only) |
|---|---|---|---|---|---|
| `odytrice/qwen4:5090-35b` | RTX 5090 (32 GB Blackwell) | 524288 (512K) | 128 | off (`draft_num_predict 0`) | 30,044 MiB |

One configuration, sized so the 5090 can also drive the Windows desktop: the
model leaves ~2.1 GB of allocatable VRAM, enough for a typical desktop
(1.2–1.7 GB) plus a small margin. Every layer and the whole KV cache stay on
the GPU.

There is no 4090 profile: the weights alone take 20.2 GB of VRAM.

## Requirements

```
set OLLAMA_KV_CACHE_TYPE=q8_0
set OLLAMA_FLASH_ATTENTION=1

export OLLAMA_KV_CACHE_TYPE=q8_0
export OLLAMA_FLASH_ATTENTION=1
```

- **Ollama 0.40.21+** (the model metadata says `requires 0.40.21`).
- **`OLLAMA_KV_CACHE_TYPE=q8_0` is required.** Ollama's default f16 cache
  nearly doubles the KV size (25 vs 13.3 KiB/token, +6 GB at 512K) and the profile no
  longer fits; Ollama then spills layers to the CPU.
- **~14 GB of free system RAM** for the Engram table (see below).
- Nothing else large on the GPU while the model is loaded (games, a second
  model, GPU-heavy browser tabs beyond normal desktop use).

## Why this configuration

Each setting trades something away. These are the trade-offs, with the
evidence behind each:

| Decision | Why | What the alternative cost |
|---|---|---|
| **q8_0 KV cache** | Recall near full context | A 1M build with q4_0 KV passed two near-full needle tests, then failed a third (missed a needle, filed later codes under the wrong vault, invented one). q5_0 / q5_1 were not adopted: needle tests cannot rule out subtler precision loss, and the KV type is server-wide, so it would lower precision for every model. |
| **All weights on the GPU, experts included** | Prefill speed | Ollama's bundled llama-server supports `--cpu-moe` / `--n-cpu-moe` / `--moe-cache-mib`, which could buy more context. But every prompt batch touches most of the 256 experts in every layer, so offloaded experts cross PCIe once per batch: an estimated several-fold prefill slowdown, plus slower decode. Offloading whole layers (`num_gpu`) is worse: it starts at block 0, so attention blocks and their caches move to the CPU. |
| **Drafting off** (`draft_num_predict 0`) | Speed and VRAM | The built-in MTP drafter needs its own f16 cache (~2.5 KiB/token, ~1.3 GB at 512K) plus ~1 GB of compute buffer, and it is slower on most real work (see [Speculative decoding](#speculative-decoding-why-it-is-off)). |
| **`num_batch 128`** | Fits without losing prefill speed | The stock batch of 512 (with drafting on) does not fit at 512K: Ollama moves layers to the CPU (54% GPU, ~100 tok/s). Batch 64 measured the same speed as 128; batch 32 was 13% slower. |
| **512K context** | Leaves room for a desktop on the same GPU | 576K fits only on a GPU with no display attached (~1.1 GB free); 640K leaves ~0.35 GB. Native 1M needs ~38 GB at q8_0. See [Context Size](#context-size). |

Smaller consequences of the architecture:

- **Prefill warms up after every load.** The 13.4 GB Engram table pages into
  RAM over the first few minutes (prefill ~650–1,000 tok/s, then
  ~2,000–2,600). Set a long `OLLAMA_KEEP_ALIVE`.
- **Don't change the thinking level mid-conversation.** The recurrent layers
  cannot rewind, so a change forces the whole conversation to be reprocessed
  (~6 min at 512K). See [Multi-turn prefix reuse](#multi-turn-prefix-reuse).
- **One conversation at a time.** Parallel requests add no throughput on one
  5090, and a second conversation evicts the first one's prefix cache.

## Upstream

| Size | Ollama source | Architecture | Modalities | Native context |
|---|---|---|---|---|
| 35B | `qwen4:latest` | `qwen4exp`: 35B MoE (256 experts, 8 routed + shared, ~3B active), 40 blocks + 1 MTP block, plus a ~20B-parameter Engram n-gram table. 56.4B total, Q4_K_M, 36 GB on disk | Text + Image in, text out | 1048576 |

### Where the weights live

| Buffer | Size | Contents |
|---|---|---|
| `CUDA0` | 20,164 MiB | All 40 blocks + MTP block + output head + vision projector (42/42 layers offloaded) |
| `CPU_Mapped` | 13,428 MiB | `per_layer_token_embd.weight` only: the Engram/PLE trigram table, `[128 x 160,003,584]` Q5_0 |
| `CUDA_Host` | 273 MiB | `token_embd.weight` (input embeddings; llama.cpp keeps input lookups on the host) |

Ollama places the Engram table in system RAM on its own. Lookups are sparse
(a few hashed trigram rows per token), so it costs little speed once paged in.

### Why the KV cache costs what it does

30 of the 40 blocks are recurrent (fixed-size state, 63 MiB total regardless
of context). Only every fourth block (3, 7, … 39) is attention, with 2 KV heads
of dimension 256, plus a lightning indexer (K only) that picks the top 2,048
tokens each query attends to. Measured from the server log:

| KV type | Attention | Indexer | Total per token | 512K | 1M |
|---|---|---|---|---|---|
| f16 (Ollama default) | 20 KiB | 5 KiB | 25 KiB | 12.8 GB | 25.6 GB |
| **q8_0** | 10.6 KiB | 2.7 KiB | **13.3 KiB** | **6.8 GB** | 13.6 GB |
| q5_0 | 6.9 KiB | 1.7 KiB | 8.6 KiB | 4.4 GB | 8.8 GB |
| q4_0 | 5.6 KiB | 1.4 KiB | 7.0 KiB | 3.6 GB | 7.2 GB |

The compute buffer also grows with context (~2.2 KiB per token), so at q8_0
each extra 64K of context costs **1,016 MiB** of VRAM (measured).

Ollama 0.40.21 passes `OLLAMA_KV_CACHE_TYPE` straight through to its bundled
llama-server, which accepts `f16, bf16, f8_e4m3, q8_0, q5_1, q5_0, q4_1,
iq4_nl, q4_0` even though Ollama only documents `f16 / q8_0 / q4_0`.

## Context Size

Measured with the 5090 otherwise empty (0 MiB before load), q8_0 KV, all 42
layers on the GPU. "Free" is what the driver reports as allocatable; it is
~0.4 GB less than total minus used, because the driver reserves that much.

| `num_ctx` | `num_batch` | Used (`nvidia-smi`) | Free | With a desktop on the same GPU (1.2–1.7 GB) |
|---|---|---|---|---|
| 393,216 (384K) | 128 | ~28,010 MiB (est.) | ~4.2 GB | comfortable |
| 458,752 (448K) | 128 | ~29,030 MiB (est.) | ~3.2 GB | comfortable |
| **524,288 (512K)** | **128** | **30,044 MiB** | **~2.1 GB** | **fits, ~0.4–0.9 GB to spare (this profile)** |
| 589,824 (576K) | 128 | 31,060 MiB | ~1.1 GB | does not fit; fine on a GPU with no display |
| 655,360 (640K) | 64 | 31,836 MiB | ~0.35 GB | does not fit; too tight even with no display |
| 1,048,576 (1M) | 64 | ~38 GB (est.) | — | does not fit at q8_0 |

If your 5090 drives no display (desktop on an iGPU or a second card), 576K
was validated as well (below); raise `num_ctx` to 589824 in a local Modelfile.

When VRAM runs out on Windows, the NVIDIA driver by default spills to system
RAM instead of failing: the model still loads, but runs several times slower.
If prefill or decode suddenly drops, check `nvidia-smi` for other processes.

## Validation

Load success is not proof of stability, so the profile was fill-tested with
GPU telemetry and a needle-in-a-haystack check: random dictionary text with
secret codes inserted at fixed depths, then one question asking for every code.
Scoring is strict: a needle counts only if its code is reported under the
right vault number.

| Build | Prompt tokens | Fill time | Needles (strict) | Decode at that depth | VRAM | GPU peak |
|---|---|---|---|---|---|---|
| **512K** (this profile) | 490,900 (94%) | 5.9 min | 5/5 (5–95%) | 60 tok/s | flat 30,062 MiB | 58 °C |
| 576K, same settings, 3 seeds | 551,260–555,824 (94%) | 6.5 min each | 33/33 (1–99%) | 52–55 tok/s | flat 31,060 MiB | — |
| 640K, batch 64, 2 seeds | 616,005–616,481 (94%) | 8.0 min each | 22/22 (1–99%) | 48–51 tok/s | flat 31,836 MiB | 61 °C |

VRAM stays flat through a fill: the cache and compute buffers are allocated
up front, so the footprint at load is the footprint under load.

For comparison, q4_0 KV at 1M scored 5/5 and 11/11 on two fills and 3/11 on a
third (953K tokens). Needle retrieval is the easy case; multi-hop reasoning
over a full window is untested at any setting.

## Performance

Measured on Ollama 0.40.21, RTX 5090, thinking off, median of 3 runs, unique
prefix per prompt to defeat prefix caching. Tuned = this profile's settings
(drafting off, small batch); short-context numbers do not depend on
`num_ctx`. Stock: `qwen4:latest` at `num_ctx 49152`, batch 512, drafting on.

| Test | Stock | Tuned |
|---|---|---|
| Prefill ~2K, right after load | 709 tok/s | 628 tok/s |
| Prefill ~30K, right after load | 1,058 tok/s | 929 tok/s |
| Prefill ~30K, warm | — | 1,840–2,240 tok/s (random words), 2,510–2,600 (real Markdown) |
| Prefill ~120K, warm | — | 1,290–1,760 tok/s |
| Prefill ~490K (one fill, average) | — | 1,390 tok/s (5.9 min) |
| Decode, prose | 114–134 tok/s | 167 tok/s |
| Decode, code | 154–178 tok/s | 167 tok/s |
| Decode after a 32K prompt | 107–145 tok/s | 147 tok/s |
| Decode at ~490K context | — | 60 tok/s |
| Reasoning question, thinking on | 750 tok, 3.5 s | 734–791 tok, 4.4–4.7 s (correct) |
| Load (file cache warm) | 10.6 s | 11.6 s |

The first prompt after a cold boot is far slower (~1 tok/s) while the Engram
table is read from disk.

### Batch size

Warm model, two ~120K-token prompts per batch size (the second run is further
into the Engram warm-up, so compare within a column):

| `num_batch` | Run 1 | Run 2 |
|---|---|---|
| 128 | 1,287 tok/s | 1,742 tok/s |
| 64 | 1,317 tok/s | 1,765 tok/s |
| 32 | 1,261 tok/s | 1,519 tok/s (-13%) |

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
a long session costs one full re-prefill.

### Speculative decoding (why it is off)

A/B on the stock tag at `num_ctx 49152`, MTP drafting on vs `draft_num_predict 0`:

| Workload | Draft on | Draft off | Winner |
|---|---|---|---|
| Prose essay | 114 tok/s | 166 tok/s | off +46% |
| Code (new module) | 154 tok/s | 191 tok/s | off +23% |
| JSON / structured | 219 tok/s | 200 tok/s | on +9% |
| Copy-edit a supplied passage | 305 tok/s | 214 tok/s | on +43% |
| Decode after a 32K prompt | 107 tok/s | 156 tok/s | off +46% |

Drafting only pays when the output is predictable, close to text already in
the prompt. On original prose, new code and long prompts it loses, and it
costs ~2.3 GB of VRAM at 512K, so the profile turns it off.

## Sampling

The profile inherits the source defaults (`temperature 1`, `top_k 20`,
`top_p 0.95`, `min_p 0`, `presence_penalty 0`, `repeat_penalty 1`). Thinking
levels are `false`, `low`, `medium`, `high` (default), `xhigh`, `max`; the
default is verbose (573 thinking tokens to say hello), so pass `"think":
false` or a low level for quick tasks.

## Notes

- `ollama ps` under-reports the footprint (~23 GB vs ~30 GB in `nvidia-smi`);
  use `nvidia-smi` or the `buffer size` lines in the server log.
- The MTP draft head is still part of the built tag (inherited from the
  source); `draft_num_predict 0` only stops it being used.
