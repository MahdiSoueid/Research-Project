---
tags:
  - llama-cpp
  - batched-bench
  - llm-testing
Info: Created with the help of LLM's and flags info taken from the llama-batched-bench --help flag
---

# `llama-batched-bench` Testing Flags Reference
> [!Note] Disclaimer:
> Created the tables for the flag with the help of LLM's and flags info taken from the llama-batched-bench --help flag


```bash
./build/bin/llama-batched-bench  -m ~/models/Meta-Llama-3.1-8B-Instruct-Q4_K_M.gguf
```

> [!note] Context notes
> - `n_kv_max = num` sets the maximum KV-cache capacity (in tokens) allocated for the benchmark run, determined by the context size (`-c`) which means if we have context of prefill and decode phases exceeding this number the request will fail/not run.
> 	- Formula: `N_KV = B(number of concurrent requests) × (PP(prefill size) + TG(decode size))`
> - This is also affected by another flags/factors :
> 	- Prompt shared (`is_pp_shared = 1`): This means the prompt section in the KV Cache will be the same for all the requests so they will share it:
> 		- Formula:`N_KV = PP(prefill size) + (B(number of concurrent requests)  + TG(decode size))`
>  - Other flags to keep in mind:
> 	 - `is_tg_separate`: Controls how is the decode phases of the concurrent requests handled:
> 		 - They are separated: Every request will compute it's respective decoding phase alone without interference.
> 		 - They are side-by-side: At each pass we will compute tokens from several decode phases of different request giving all of the other the chance to be computed.




## 1. Batching & Workload Sizes

| Flag                           | Default          | What It Controls (Testing Focus)                                                                                                                                        |
| :----------------------------- | :--------------- | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `-b, --batch-size N`           | `2048`           | Logical maximum batch size (tokens queued into a single decode call used for concurrent requests to manage how much each requestor can have in term of tokens per pass) |
| `-ub, --ubatch-size N`         | `512`            | Physical maximum micro-batch size (tokens executed together in one pass/llm-decode call)                                                                                |
| `-c, --ctx-size N`             | `0` (model max)  | Total prompt/KV context window size (`0` = model default)                                                                                                               |
| `-n, --predict, --n-predict N` | `-1` (infinity)  | Number of tokens to predict/generate                                                                                                                                    |
| `-npp n0,n1,...`               | —                | Swept prompt token counts (`batched-bench`)                                                                                                                             |
| `-ntg n0,n1,...`               | —                | Swept text generation token counts (`batched-bench`)                                                                                                                    |
| `-npl n0,n1,...`               | —                | Swept number of parallel prompts/sequences (`batched-bench`)                                                                                                            |
| `-np, --parallel N`            | `1`              | Number of parallel sequences to decode                                                                                                                                  |
| `-pps`                         | `false`          | Whether the prompt is shared across parallel sequences (`batched-bench`)                                                                                                |
| `-tgs`                         | `false`          | Whether text generation is separated across parallel sequences (`batched-bench`)                                                                                        |
| `--keep N`                     | `0` (`-1` = all) | Number of initial prompt tokens to keep when context shifts                                                                                                             |
| `--swa-full`                   | `false`          | Use full-size SWA (Sliding Window Attention) cache                                                                                                                      |
| `--output-format {md\|jsonl}`  | `md`             | Output format for `batched-bench` results                                                                                                                               |

---

## 2. GPU, Offloading & Device Placement

| Flag                                   | Default           | What It Controls (Testing Focus)                                                   |
| :------------------------------------- | :---------------- | :--------------------------------------------------------------------------------- |
| `-ngl, --gpu-layers, --n-gpu-layers N` | `auto`            | Max layers stored in VRAM (`auto`, `all`, or exact count)                          |
| `-dev, --device <dev1,dev2,..>`        | all               | Comma-separated devices for offloading (`none` = no offload); use `--list-devices` |
| `-ts, --tensor-split N0,N1,N2,...`     | proportional      | VRAM offload fraction ratio across GPUs (e.g., `3,1`)                              |
| `-cmoe, --cpu-moe`                     | `false`           | Keep all Mixture-of-Experts (MoE) weights on CPU                                   |
| `-ncmoe, --n-cpu-moe N`                | —                 | Keep MoE expert weights of first `N` layers on CPU                                 |
| `--moe-cache-mib N`                    | `0` (disabled)    | GPU cache size (MiB) for CPU-resident MoE experts                                  |
| `--moe-cache-cpu-share F`              | `0.00` (`0`..`1`) | Share of MoE cache misses computed on CPU once cache is full                       |




---

## 3. KV Cache, Attention & Memory / Loading

| Flag                                              | Default                 | What It Controls (Testing Focus)                                                                             |
| :------------------------------------------------ | :---------------------- | :----------------------------------------------------------------------------------------------------------- |
| `-fa, --flash-attn [on\|off\|auto]`               | `auto`                  | Enable/disable/auto-select Flash Attention                                                                   |
| `-kvo, --kv-offload` / `-nkvo, --no-kv-offload`   | enabled                 | Offload KV cache to GPU vs. keep on host                                                                     |
| `-kvu, --kv-unified` / `-no-kvu, --no-kv-unified` | auto (on if slots auto) | Single unified KV buffer shared across sequences (`batched-bench`)                                           |
| `-ctk, --cache-type-k TYPE`                       | `f16`                   | KV cache data type for K (`f32`, `f16`, `bf16`, `f8_e4m3`, `q8_0`, `q4_0`, `q4_1`, `iq4_nl`, `q5_0`, `q5_1`) |
| `-ctv, --cache-type-v TYPE`                       | `f16`                   | KV cache data type for V (same allowed types as `-ctk`)                                                      |
| `-lm, --load-mode MODE`                           | `auto`                  | Model load mode (`auto`, `none`, `mmap`, `mlock`, `mmap+mlock`, `dio`)                                       |
| `-lzm, --lazy-mode MODE`                          | `auto`                  | On-demand tensor row reading (`on`, `auto` for >4 GiB, `off`)                                                |



---

## 4. CPU Threads, Affinity & Profiling

| Flag                                          | Default             | What It Controls (Testing Focus)                       |
| :-------------------------------------------- | :------------------ | :----------------------------------------------------- |
| `-t, --threads N`                             | `-1`                | CPU threads used during token generation               |
| `-tb, --threads-batch N`                      | same as `--threads` | CPU threads used during batch/prompt processing        |
| `-C, --cpu-mask M` / `-Cr, --cpu-range lo-hi` | `""` / none         | CPU affinity mask (hex) or core range for generation   |

