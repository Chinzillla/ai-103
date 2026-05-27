# Access model benchmarks

Helps you identify top-performing models for specific metrics or scenarios

- In the model catalog, view the Model leaderboard
- detailed benchmarks on a specific model, open its model card and select the Benchmarks tab

# Quality benchmarks

Provides a high-level overview by averaging accuracy scores across multiple benchmark datasets that measure reasoning, knowledge, question answering, mathematical capabilities, and coding skills.

- Arena-Hard - adversarial question answering
- BIG-Bench Hard - reasoning capabilities
- GPQA - graduate-level multi-discipline questions
- HumanEval+ and MBPP+ - code generation tasks
- MATH - mathematical reasoning
- MMLU-Pro - general knowledge assessment
- IFEval - instruction following

# Safety benchmarks

Safety metrics ensure models don't generate harmful, biased, or inappropriate content.

Harmful behavior detection
- Attack Success Rate (ASR) (lower values indicate safer)
- Standard harmful behaviors - cybercrime, illegal activities, general harm
- Contextually harmful behaviors - misinformation, harassment, bullying
- Copyright violations - reproducing copyrighted material

Toxic content detection
- ToxiGen dataset - measure adversarial and implicit hate speech (Higher F1 scores indicate better)

Sensitive domain knowledge
- WMDP (Weapons of Mass Destruction Proxy) - measure model knowledge in biosecurity, cybersecurity, and chemical security (Higher WMDP score more dangerous)

# Cost benchmarks

Cost benchmarks in Microsoft Foundry display pricing for serverless API deployments and Azure OpenAI models

- Cost per input tokens - price for processing 1 million input tokens (the text you send to the model)
- Cost per output tokens - price for generating 1 million output tokens (the text the model produces)
- Estimated cost - combines input and output costs using a typical 3:1 ratio (Lower values indicate more cost-effective models)

# Performance benchmarks

Performance metrics measure how quickly and efficiently models respond to requests

Latency
- Latency mean - average time in seconds to process a request
- Latency P50 (median) - 50% of requests complete faster than this time
- Latency P90 - 90% of requests complete faster than this time
- Latency P95 - 95% of requests complete faster than this time
- Latency P99 - 99% of requests complete faster than this time
- Time to first token (TTFT) - time until the first token arrives when using streaming

Throughput
- Generated tokens per second (GTPS) - output tokens generated per second
- Total tokens per second (TTPS) - combined input and output tokens processed per second
- Time between tokens - interval between receiving consecutive tokens