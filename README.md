# Local LLM Benchmarks

## Hardware

- **CPU:** Intel Core i7-7820X, 8C/16T
- **GPUs:** RTX 5060 Ti 16 GB + RTX 4060 Ti 16 GB
- **RAM:** 64 GB → 96 GB → 128 GB
- **PCIe:** 3.0 ×8 per GPU
- **OS:** Linux

## Same-model engine comparisons

For each comparison, values are presented in the same order as the engines.

| Model | Engines | Input tokens | Prefill (t/s) | Decode (t/s) | Peak RAM (GiB) | Decode gain |
|---|---|---:|---:|---:|---:|---:|
| Qwen3.8 Flash Next IQ3_XXS | Strata → Basalt | 8,139 | 872 → 1,086 | 61.8 → 93.9 | 46.47 → 46.12 | **+52%** |
| Qwen3.8 Flash Next IQ3_XXS | Strata → Basalt | 32,715–32,716 | 1,618 → 2,110 | 60.9 → 94.6 | 46.61 → 46.33 | **+55%** |
| Qwen3.8 Flash Next IQ3_XXS | Strata → Basalt | 245,708 | 1,821 → 1,926 | 50.1 → 88.2 | 47.26 → 46.30 | **+76%** |
| Qwen3.8 Flash Next Q4_K_M | Strata → Basalt | 8,139 | 524 → 698 | 31.9 → 39.6 | 68.44 → 68.80 | **+24%** |
| Qwen3.8 Flash Next Q4_K_M | Strata → Basalt | 32,715 | 999 → 1,273 | 33.2 → 35.0 | 68.62 → 68.87 | **+5%** |
| Qwen3.8 Flash Next Q4_K_M | Strata → Basalt | 261,880 | 1,176 → 1,262 | 28.2 → 37.5 | 70.27 → 70.27 | **+33%** |
| GLM-5.3 Flash Maya-S24 | Maya → Basalt | ~8,192 | 443.5 → 40.4 | 14.93 → 12.38 | — → 73.73 | −17% |
| DeepSeek V4.1 Flash Maya-XS IQ1_S | Maya → Tandem.cpp | 8,183 | 451.5 → 216.5 | 5.48 → 13.55 | 99.4 → 111.7 | **+147%** |

The Qwen comparisons used a 262,144-token context window, while the DeepSeek comparison used a 32,768-token window. GLM uses a historical comparison with different speculation and cache settings; its prefill figures are from the initial pass and decode figures are from repeated prompts.

## Long-context and vision benchmarks

| Model | Engine | Context window | Input tokens | Prefill (t/s) | Decode (t/s) | Peak RAM (GiB) |
|---|---|---:|---:|---:|---:|---:|
| Feyospace S1 Q4_K_M | llama.cpp | 262,144 | 262,016 | 428 | 8.5 | — |
| Qwen3.8 Flash Next IQ2_XS | Strata Vision | 262,144 | 342 | 171.8 | 72.4 | — |
| Qwen3.8 Flash Next IQ3_S | Strata Text | 262,144 | 261,068 | — | 44.4 | 49.22 |
| Qwen3.8 Flash Next IQ3_S | Basalt Vision | 262,144 | 261,880 | 1,803 | 70.7 | 45.81 |
| GLM-5.3 Flash Maya-S24 | Maya | 524,288 | 262,139 | 685.6 | 14.3 | — |
| GLM-5.3 Flash Maya-S24 | Maya | 262,144 | 261,102 | 705.2 | 12.2 | 83.29 |
| DeepSeek V4.1 Flash Maya-XS IQ1_S | Maya | — | 131,069 | 875.2 | 9.5 | — |
| DeepSeek V4.1 Flash Orca Mix-128G | Basalt | 32,768 | 32,492 | 1,512 | 25.5 | — |
| DeepSeek V4.1 Flash Orca Mix-128G | Basalt | **1,048,576** | **1,048,413** | **1,427** | **19.5** | ≈96 |

The 1M-context DeepSeek test recorded peak VRAM usage of **14.7 / 15.1 GiB**, with zero service swap.

Peak RAM figures represent sampled system-wide memory usage. The 1M-context RAM figure is estimated from approximately 123 GiB usable RAM and a minimum of 27.27 GiB available. Feyospace's long-context run generated nine output tokens. Missing values are marked with —.

## Basalt community benchmark

| Model | Prefill 16K | Prefill 64K | Decode |
|---|---:|---:|---:|
| DeepSeek V4.1 Flash IQ1_S | 1,139.1 t/s | 1,422.9 t/s | **42.1 t/s** |

[View my official benchmark submission](https://github.com/jesdga95/basalt/pull/3457)
