```bash
gpurun ./build/bin/llama-bench   -m ~/models/Meta-Llama-3.1-8B-Instruct-Q4_K_M.gguf   -ngl 99   -b 128,256,512   -ub 32,64,128   -fa 1   -nkvo 0   -p 128,256,512   -n 128,256,512   -r 3 -o csv > ~/data-tests/bench_test_a_batch_size.csv
```
- test different batching sizes and micro batch sizes with varying sizes of input

```bash
gpurun ./build/bin/llama-bench   -m ~/models/Meta-Llama-3.1-8B-Instruct-Q4_K_M.gguf   -ngl 99   -b 128   -ub 32   -fa 0,1   -nkvo 0,1   -p 128,256,512   -n 128,256,512   -r 3 -o
 csv > ~/data-tests/bench_test_b_kvCache_fa.csv
```
* Test the effect of the location of kv cache and fa with varying input and output sizes