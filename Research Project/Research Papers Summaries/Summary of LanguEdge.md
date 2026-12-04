[[Lannurien et al. (2026)]]

- LLM's suffers in edge due to limited resources so SLM's(Small language models ) are encouraged to be used

- they are testing the quality of responses with some benchmarks , and testing the the quality of service in terms of throughput and resource usage , latency etc...

- They are more or less designing a benchmark/test suite that is compatible with multiple architectures (86 and ARM CPUs; discrete and integrated GPUs) and evaluates SLM's and released it as opensource)

- Motivations of edge: most of the stuff used deployed LLM's far on cloud servers but this costs in increased latency and sometimes if the connection is bad or lost you will have no benefit

- the testbench uses llama.cpp as inference engine that uses GGUF which makes it adoptable to most architectures and can be modified to use more benchmarks and models by adding them

- For their test they only use models without MoE

- they used models from across the globe and used different benchmarks

- quantization affects prefill and decode phase differently
- Since prefill is compute extensive quantization which makes the weights less memory extensive does not make a difference
- Decode phase on the other hand requires the weights to be reloaded at each phase which makes it more memory extensive which makes quantization effective , the results for the CPU is that both are memory extensive making it better for both cases this is observed while looking at the whiskers

- We can see that kv cache grows and utlizes the highest memory percentage as the context grows.
- Also we can see that quantization has less kv cache footprint when the context is smaller but becomes not that effective as the context grows compared to normal size

Research questions:
- (1)Quantization sensitivity: how does quantization affect benchmark quality across model families, and are maximum precision model weights justified?
	- from the graphs we can see that quantization does not have a general effect on the model performance since most of them have the same scores even for extremely quantized modes. 
	- Mostly benchmarks that use mcq as a method to test have stable performance except for humane val as it needs text generation  which is highly evident in llama model
	- We can say it is depending on the model used.
	- a key takeaway is that when we have a limited memory it is better to have a highly quantized model of a big model instead of a small model using all the precision.
- (2) Performance frontier: what are the dynamics at play between generative quality and inference performance?
	- we can see that the difference of quantizations does not effect the pareto front as much as it only degrade throughput what matters is the original model  mostly.
	- The results between the CPU and GPU follow the same trends mostly but what differs is that for cpu the tasks are compute based
	- performance is a tradeoff with quality  determined by the model family
	- throughput depends on quantization's ; the model size is not a deciding factor in terms of quality.
- (3) Inference vs system efficiency: do configurations that perform best in terms of inference performance also minimize deployment footprint (i.e., CPU load, peak memory, model size, energy consumption), or is there a tension between runtime performance and system efficiency?
	- for GPU throughput is inversely proportional to size , latency , quality , ttft and energy consumption meaning that the higher throughput the less powerful and size of model  but throughput is near orthogonal for energy does not affect it directly as other metrics
	-  same hold for CPU except for energy which is strictly effecting energy consumption
	- this is also confirmed in the pca figure where we have inverse relations between throughput and other metrics
- (4) Hardware heterogeneity: do the inference vs system trade-offs established on the edge workstation using a dedicated GPU transfer to an edge SoC with a shared memory bus?
	- SoC has a problem of having the original models to be run only at the gpu but can run all the quantized ones
	- Regarding energy the SoC nano has bad energy footprint considering that the inference performance is bad the AGX sits in the midlle and closer to the median while the workstation has the worst energy performance but best throughput
	- SoC does not perform well with inference tasks and consume alot of energy
- (5) Task type consistency: are model-quantization quality rankings stable across benchmarks, or does task type expose model family-task affinity?
	- The choice of model is per task in order to have the best quality as some perform the best on certain benchmarks that require coding and generation while having worse performance compared to other on mcq and vice versa