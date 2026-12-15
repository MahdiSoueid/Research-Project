## 1- First batch of tests using llama-bench to understand syntax and get more familiar with the tool 
```bash
gpurun ./build/bin/llama-bench   -m ~/models/Meta-Llama-3.1-8B-Instruct-Q4_K_M.gguf   -ngl 99   -b 128,256,512   -ub 32,64,128   -fa 1   -nkvo 0   -p 128,256,512   -n 128,256,512   -r 3 -o csv > ~/data-tests/bench_test_a_batch_size.csv
```
- test different batching sizes and micro batch sizes with varying sizes of input

```bash
gpurun ./build/bin/llama-bench   -m ~/models/Meta-Llama-3.1-8B-Instruct-Q4_K_M.gguf   -ngl 99   -b 128   -ub 32   -fa 0,1   -nkvo 0,1   -p 128,256,512   -n 128,256,512   -r 3 -o
 csv > ~/data-tests/bench_test_b_kvCache_fa.csv
```
* Test the effect of the location of kv cache and fa with varying input and output sizes

## 2- batch of tests using llama-batched-bench to understand syntax and get more familiar with the tool under concurrency


```bash
gpurun ./build/bin/llama-batched-bench   -m ~/models/Meta-Llama-3.1-8B-Instruct-Q4_K_M.gguf  -ngl 99   -c 8192   -b 256,512   -ub 128,256   -fa on -kvo -npp 128,256,512   -ntg 128,256,512  -npl 1,2,4,6,8 --output-format jsonl \ | jq -r '(.[0] | keys_unsorted) as $keys | $keys, map([.[ $keys[] ]])[] | @csv' \ > ~/data-tests/bench_test_c.csv
gpurun ./build/bin/llama-batched-bench \ -m ~/models/Meta-Llama-3.1-8B-Instruct-Q4_K_M.gguf \ -ngl 99 \ -c 8192 \ -b 256,512 \ -ub 128,256 \ -fa on \ -kvo \ -npp 128,256,512 \ -ntg 128,256,512 \ -npl 1,2,4,6,8 \ --output-format jsonl | jq -rs ' select(length > 0) | (.[0] | keys_unsorted) as $k | $k, (.[] | [.[$k[]]]) | @csv ' > ~/data-tests/bench_test_c.csv
```

