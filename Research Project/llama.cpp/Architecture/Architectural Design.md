![[Pasted image 20261207161723.png]]
Architecture:
- Layer 1: Model loading
	- The model is loaded as a GGUF file which contains all the weights, embeddings and metadata and is then parsed by a GGUF parses that extracts what is needed.
	- What usually happens is that the mmap is used in order to map the pages to be accessed by need instead of loading the whole in the RAM.
- Layer 2: Compute Backends
	- What makes it portable is that is contains backends that supports most of the architectures CPU( ARM , x86) , GPU (CUDA , Volkan etc...) 
- Layer 3: KV cache & context management
	- has a paged KV cache system similar to vLLM which allows the memory to be managed via blocks that reduce fragmentation issues.
- Layer 4: Speculative decoding and MTP
	- Newly added in 2025 to support multi token prediction , self-speculative decoding ( a small model to predict along with the original model) and grammar based decoding ( decrease the vocab as per the grammar rules)


Modes:
- llama-cli: command and query the token directly through the command line
- llama-server: exposes and api that lets you interact with the model via an HTTP Api server that serves JSON
- llama-bench : benchmarking tool to test different setups , quantization's and parallelism level etc...
- llama-quantize: responsible for the conversion of any gguf file format to any quantization level