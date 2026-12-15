- It is a single process to be as lightweight as possible except when we have the llama-server as it becomes more complex to handle multiple requests if queried.

**Creating the environments:**
```bash
git clone https://github.com/ggml-org/llama.cpp
cd llama.cpp
cmake -B build
cmake --build build --config Release -j
```

- This is a simple build that creates the binaries needed to run llama.cpp that are in build/bin
- It usually creates the binariesbased on your environment and certain flags to enable some backends for certain gpu's

**Some flags to consider during building:**
``` bash
-DLLAMA_CURL=ON // Enable the `-hf` HuggingFace download path (requires libcurl)
-DLLAMA_BUILD_SERVER=OFF // Skip building llama-server
-DGGML_CUDA=ON // enable the Nvidia GPU Backend or search other backends to enable
```

**How to get models:**
- Download an open-weight model from the web using the GGUF format under models (curl / wget)
- Pass the `-hf <repo>` flag which fetches the model from the HuggingFace cache  through `common/download.cpp` and `common/hf-cache.cpp`