---
tags:
  - llama-cpp
  - llm-inference
Info: Generated format with the help of LLM's
---

# `llama.cpp` CLI Flags Reference

```bash
./build/bin/llama-cli  -m ~/models/Meta-Llama-3.1-8B-Instruct-Q4_K_M.gguf
```

> [!note] General Notes
> - Note the flags bellow are for all commands unless explicitly mentioned
> - All the commands used in `llama.cp` are in `/build/bin` so you need to add it to each time you run the commands depending on your location

## Flags & Explanations

| Flag                                          | Default / Values                                          | Command Scope         | Explanation                                                                                                                             |
| :-------------------------------------------- | :-------------------------------------------------------- | :-------------------- | :-------------------------------------------------------------------------------------------------------------------------------------- |
| `-m /pathToModel`                             | —                                                         | All commands          | To choose the model you have the `-m /pathToModel` flag to use in case you have downloaded the model                                    |
| `-b, --batch-size N`                          | `2024`                                                    | All commands          | Choosing the batch size of the decode step                                                                                              |
| `-fa, --flash-attn [on\|off\|auto]`           | `[on\|off\|auto]`                                         | All commands          | Enabling or disabling flash attention                                                                                                   |
| `-f prompt.txt`, `--file`                     | —                                                         | All commands          | Feed a prompt file                                                                                                                      |
| `-st`, `--single-turn`                        | —                                                         | All commands          | Exits immediately after answering the question instead of an interactive mode                                                           |
| `--perf`                                      | —                                                         | All commands          | Display metrics and performance results                                                                                                 |
| `-p`                                          | —                                                         | All commands          | Add the prompt in the command directly                                                                                                  |
| `-np`, `--parallel N`                         | `1`                                                       | `llama-server`        | specify the number of concurrent requests used in `llama-server`                                                                        |
| `-np`, `--parallel N`                         | —                                                         | `llama-batched-bench` | Number of parallel requests to decode simultaneously used in `llama-batched-bench`                                                      |
| `--cache-idle-slots`, `--no-cache-idle-slots` | —                                                         | `llama-server`        | specify if idle KV cache slots are saved to the prompt cache on new tasks used in `llama-server`                                        |
| `-kvo`, `-nkvo`, `--no-kv-offload`            | `on`                                                      | All commands          | Place the KV cache either in VRAM (`-kvo`) or forces it into system RAM (`-nkvo` or `--no-kv-offload`)                                  |
| `-ngl`, `--n-gpu-layers N`                    | `auto`<br>(`0`: CPU only; `99` or `-1`: Full GPU Offload) | All commands          | Number of transformer layers offloaded to GPU VRAM                                                                                      |
| `-ts`, `--tensor-split X,Y`                   | —                                                         | All commands          | VRAM allocations ratio across multiple GPU's                                                                                            |
| `-t`, `--threads N`                           | —                                                         | All commands          | Number of CPU threads used during single decode                                                                                         |
| `-ub`, `--ubatch-size`                        | `512`                                                     | All commands          | Set physical micro-batch size i.e the maximum number of tokens actually executed together in one forward pass of the GGML compute graph |
| `-n`                                          |                                                           |                       | sets the prompt length number                                                                                                           |