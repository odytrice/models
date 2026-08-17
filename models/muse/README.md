# Muse

Muse Glimmer profile for Ollama, published as `odytrice/muse`.

The card name is shortened to `muse`; the upstream model is Meta's Muse
Glimmer 30B.

This card does not use the `<gpu>-<size>` tag scheme the other cards use. A
per-GPU split would be meaningless here — context is capped by the source GGUF
rather than by VRAM, so a 24 GB and a 32 GB card get the identical profile.

Meta's Apache 2.0 agentic model — distilled from Muse Spark and built for
local tool use, multi-step reasoning, and failure recovery rather than for
general chat.

## Tags

| Tag | Quantization | `num_ctx` | Speculative decoding |
|---|---|---|---|
| `odytrice/muse:30b` | Ollama Q4_K_M (~18 GB) | 131072 | dFlash draft (+1.6 GB) |
| `odytrice/muse:latest` | Ollama Q4_K_M (~18 GB) | 131072 | dFlash draft (+1.6 GB) |

Both tags are the same build from `30b/Modelfile`; `latest` is the convenience
alias so `ollama run odytrice/muse` works.

Ollama publishes only `30b` (~18 GB), `30b-q4_K_M-dflash` (~19.8 GB) and
`30b-mlx` (~21 GB, Apple silicon); there is no `q8_0` or `bf16` tag to build a
higher-precision variant from the way `gemma4:5090-12b` has one.

## Speculative decoding

These profiles build on `muse-glimmer:30b-q4_K_M-dflash` rather than the plain
`30b` tag. It is not a different quantization — the model and projector layer
digests are byte-identical to `30b`. It adds a 1.6 GB dFlash draft model that
proposes tokens the 30B verifies in batch, and sets `draft_num_predict 3`.
Output quality is unchanged by construction; only decode speed moves.

The speedup depends entirely on how predictable the output is. Measured on a
4090 at 131072, `temperature 0`, both builds fully resident on GPU:

| Workload | Plain `30b` | dflash | Gain |
|---|---|---|---|
| Verbatim copy / edit of supplied text | 39.3 tok/s | 55.9 tok/s | 1.42x |
| Open-ended code + explanation | 39.3 tok/s | 40.5 tok/s | 1.02x |

So it is close to free on refactors, diffs, rewrites, and structured or
repetitive output, and close to nothing on open-ended reasoning. Since the
agentic workloads this model targets skew toward reading and editing existing
text, the trade is worth the VRAM here — but on a card where the extra ~4 GB
would force CPU offload, build from plain `muse-glimmer:30b` instead and lose
nothing but the speedup.

Requires Ollama 0.32.8 or newer; older clients cannot load the draft layer.

## Upstream

| Size | Upstream | Architecture | Modalities | Native context |
|---|---|---|---|---|
| 30B | `meta-models/Muse-Glimmer-30B` | Dense causal transformer, 52 layers, hidden 6656, GQA 32 query / 2 KV heads, head dim 128 | Text + Image in, text out (~1.8B ViT-G/14 encoder) | 131072 (documented up to 262144) |

~29.6B parameters, Apache 2.0.

## Environment

Always set these before running Ollama:

```
set OLLAMA_KV_CACHE_TYPE=q8_0
set OLLAMA_FLASH_ATTENTION=1

export OLLAMA_KV_CACHE_TYPE=q8_0
export OLLAMA_FLASH_ATTENTION=1
```

## Context Size

The 32:2 GQA ratio makes the KV cache unusually cheap: 2 KV heads x 128 head dim
x 2 (K and V) x 52 layers is ~26 KB per token at `q8_0` cache, so 131072 tokens
costs roughly 3.5 GB and 262144 costs roughly 7 GB. Against ~18 GB of weights
that leaves the 4090 comfortable at full native context — unlike the 27B dense
profiles, this model is not context-constrained on 24 GB.

131072 is a hard ceiling rather than a tuning choice. The packaged GGUF reports
`muse-glimmer.context_length: 131072`, and Ollama silently clamps any larger
`num_ctx` to it — a profile built with 262144 still loaded at 131072 under
`ollama ps`. Meta documents the architecture as supporting up to 262144, but
that requires RoPE scaling this GGUF does not carry (`rope.freq_base` 500000).

This is why there is one profile instead of a per-GPU pair: the extra VRAM on a
32 GB card buys nothing here. The genuine upgrade for a larger card would be a
higher-precision build — Unsloth's `UD-Q6_K_XL` at 20-22 GB — which Ollama's
library does not publish; see Notes.

The draft model narrows the margin. Verified on a 4090: ~20 GB resident,
`100% GPU`, no CPU offload at 131072 — about 4 GB spare on a 24 GB card, down
from roughly 8 GB before the draft layer. That is still a clean fit on a
headless card, but a desktop session holding 3-4 GB will consume most of what
is left. If `ollama ps` shows CPU offload, drop to 98304 before considering the
plain `30b` source.

`ollama ps` misreports SIZE for draft builds — it showed 2.4 GB against an
actual ~20 GB of VRAM. Trust `nvidia-smi` for footprint and read `ollama ps`
only for the PROCESSOR column.

## Sampling

Meta's published defaults:

```
temperature 1.0
top_p       0.95
top_k       64
```

Note `top_k 64` — higher than the `top_k 20` used by the Qwen 3.6 / 3.8
profiles. Carrying a Qwen client config across will be wrong.

The model exposes adjustable reasoning effort (`low`, `medium`, `high`,
`xhigh`) to trade compute against answer depth. These profiles do not pin a
level; set it per request.

`draft_num_predict 3` also arrives from the source and is left unpinned in the
Modelfile. It is how many tokens the draft model proposes per verification
step; raising it trades a larger wasted batch on a rejected guess against a
longer accepted run. 3 is conservative and caps the speedup ceiling.

## Notes

The profiles build on a published `muse-glimmer` Ollama tag rather than a
direct Hugging Face GGUF import, following the same compatibility precedent as
the Qwen 3.6 / 3.8 profiles.

Unsloth publishes a `UD-Q6_K_XL` build at 20-22 GB that would fit a 5090 with
room for KV cache and would be a genuine quality upgrade over 4-bit. It is a
direct HF GGUF import, which this repo has avoided after malformed template and
projector artifacts on earlier Ollama releases — worth testing, but not what
these profiles ship.
