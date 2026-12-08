``` bash
./build/bin/llama-cli  -m ~/models/Meta-Llama-3.1-8B-Instruct-Q4_K_M.gguf
```
**Note the flags bellow are for all commands unless explicitly mentioned**

- All the commands used in llama.cp are in `/build/bin` so you need to add it to each time you run the commands depending on your location
- To choose the model you have the `-m /pathToModel` flag to use in case you have downloaded the model
- Choosing the batch size of the decode step `-b, --batch-size N` the default is `2024`
-  Enabling or disabling flash attention `-fa, --flash-attn [on|off|auto]`
- Feed a prompt file `-f prompt.txt ` `--file`
- Exits immediately after answering the question instead of an interactive mode `-st` `--single-turn`
- Display metrics and performance results `--perf`
- Add the prompt in the command directly `-p`
- specify the number of concurrent requests used in llama-server `-np` `--parallel N` default is 1
- Number of parallel requests to decode simultaneously `-np` `--parallel N` used in llama-batched-bench
-  specify if idle KV cache slots  are saved to the prompt cache on new tasks used in `llama-server` `--cache-idle-slots`  `--no-cache-idle-slots`
- Place the KV cache either in VRAM `-kvo`or forces it into system RAM `-nkvo ` or non `--no-kv-offload` default is on
- Number of transformer layers offloaded to GPU VRAM default is `auto` `-ngl`   `--n-gpu-layers N` 
	- `0` CPU only
	- `99 or -1` Full GPU Offload
- VRAM allocations ratio across multiple GPU's
	-  `-ts`  `--tensor-split X,Y`
- Number of CPU threads used during single decode `-t` `--threads N`
- Set  **physical micro-batch size** i.e the maximum number of tokens actually executed together in one forward pass of the GGML compute graph `-ub` `--ubatch-size` default `512`