>[!Note] Things to consider
> Try to offer solutions while testing on new state-of-art models with GQH , MoE , etc... because they have certain optimizations that will make our optimization moretangible in real life.
>
- ## scheduling(latency vs throughput):
	- Prefill priority: causes generation stalling as in it will delay current decodes which affect TPOT & TBT and stalls generation.
	- Decode priority: causes delays for newly admitted requests.
	- Sarathi-serve: cuts the long prefills into smaller ones and combines them with decode requests in one batches (serves both new requests and current decode requests)
- ## Memory management:
	- Paged attention: 
	- 
