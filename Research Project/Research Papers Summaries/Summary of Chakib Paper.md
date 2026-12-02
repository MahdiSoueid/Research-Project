[[Chakib 2025]]

- this study aims to characterize and model the energy efficiency of CPU and GPU executions as a function of load and system configurations to understand the effect of such factor on the performance and open the door to optimizations.
- this study checks the energy consumptions on edge with varying contexts ( input/output)  and power modes

- they model the computations and energy usage as memory extensive and compute extensive 

- They did some benchmarks to find the rooflines of the metrics instead of relying only on what the gpu is marketed to do

- they also did used the model graphs from the llama.cpp inference engine to model the computations and memory accesses to be as close as possible to what they are testing ( model inference in this case) instead of having random benchmarks that push it to the limit but with different computations

- then they tested it on a T1000 and got similar results except for memory Q as the NCU measures real data transfer on the memory busses.

- for energy rooflines they used benchmarks that simulate compute , memory and combined extensive tests to make them.

- The experiments are performed on the CPU and GPU of an NVIDIA Jetson Orin Nano Super Developer Kit card. The CPU features 6 Arm Cortex-A78AE cores, while the GPU is based on the NVIDIA Ampere architecture and features up to 4 TPCs.

- The model used is Qwen2.5-0.5B-Instruct in GGUF format with weights in FP16.

- flash attention is disabled to have comparable results between the cpu and gpu executions and each test the other hardware component is disabled 

![[Pasted image 20261201132726.png]]
these are the inputs available from the hardware used.

- Q1: How does the gap between CPU and GPU in performance and power efficiency scale with arithmetic intensity and system configurations? this test is done on the rooflines instead of LLM's
	- GPU outperforms the CPU performance and energy utilization at most all the configs. The performance and energy consumption are the closest at the level of the memory intensive parts while as it transitions to compute extensive the gap grows rapidly.
	- CPUC-H is the closest to the bridge the gap for GPU performance but not by much.
	- CPUC-L is the worst performance compared to the GPU one.
	- At memory level they are close since what matters is memory accesses and how shared memory is efficiently used
	- The gap at compute extensive is due to the load being utilized better since it better fits the GPU archeticture
- Q2: To what extent are the CPU/GPU gaps highlighted by the Rooflines found during the actual execution of the prefill and decode phases, and how do these gaps evolve depending on the system configurations?
	- the prefill and decode are in the memory extensive region for the gpu since flash attention is disabled as he computation of attention is memory extensive as it requires a lot of copying from shared to global memory. Note that decode is close to the compute section
	- for the cpu the prefill is in the memory region but the decode is in the compute section
	- In the decode the CPU is actually pretty close to the GPU performance mainly due to the fact that parallelism is not exploited as much at that phase it is more of a memory management part
	- As expected cpuc-h bridges the gap between gpu and cpu while the low version makes it worse but all of those are on the level of prefill since decode is pretty similar same observation can be seen for the energy
- Q3: Do internal and external energy measurements lead to the same relative variations and the same classification of configurations?
	- Overall both modes agree in the trend of how energy evolves across modes and different prefill and decode phases.