# LLM Notes — Vault Structure

Most of the notes are inspired by the Stanford CME295 course.

> **Disclaimer:** LLMs have been used for **formatting and folder organization only**. No note content has been rewritten, edited, or altered.

## Folder Structure

### `01 - Foundations & Models`
Core concepts of Large Language Models, Transformer variants, tokenization, positional encoding, and scaling behavior.
- [[LLM]]
- [[Transformers]]
- [[BERT]]
- [[GPT]]
- [[Scaling laws]]
- [[Tokenization]]
- [[Position Information]]

### `02 - Transformer Architecture`
Internal building blocks of Transformer models.
- [[Encoder]]
- [[Decoder]]
- [[Attention Mechanism]]
- [[Feed Forward Network]]
- [[Residual connections]]
- [[MoE]]

### `03 - Attention Optimizations`
Architectural and kernel-level optimizations to standard multi-head attention.
- [[Flash attention]]
- [[Group-Query attention]]
- [[Sliding window attention]]

### `04 - Inference & Memory Management`
Autoregressive generation lifecycle, decoding strategies, KV cache mechanics, and memory fragmentation/management techniques.
- [[Process of the inference]]
- [[Prefill Phase]]
- [[Decode Phase]]
- [[Next Token Prediction]]
- [[KV Cache]]
- [[Memory Management]]
- [[Fragmentation]]
- [[Paged Attention]]
- [[Radix Attention]]

### `05 - Multi-Tenant Serving & Scheduling`
Serving multiple concurrent users, request batching, scheduling policies, and high-throughput serving engines.
- [[Multi-Tenant Environments]]
- [[Multi-user inference]]
- [[Batching]]
- [[Scheduling Policy]]
- [[Sarathi-Serve]]
- [[vLLM]]

### `06 - Edge Deployment & Runtimes`
Adapting LLMs for resource-constrained edge environments and lightweight/portable inference runtimes.
- [[Adaptation to the Edge]]
- [[SLICE]]
- [[llama.cpp]]
- [[ollama]]
- [[MLC LLM]]

### Root Files
- [[Readme]] — Vault overview and directory map.
- [[Presentation LLM's Rubrik]] — Presentation notes/rubric.

---

