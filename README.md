### Hi, I'm Bhaskar

AI leader based in London. I lead teams that take LLM systems from prototype to production, and I have put many of them into production.

I stay hands-on. I still design, build and ship systems myself, and I run open experiments on retrieval, fine-tuning and deployment. I publish the code, the data and the numbers, including the results that went against me.

#### Hands-on work

- **[rag-bake-off](https://github.com/th3jarvis/rag-bake-off)**: built and benchmarked ten RAG pipelines on real 10-K filings from Apple, Berkshire Hathaway, AMD and Boeing. Showed that a well-tuned vector baseline matches vectorless PageIndex (50/54 against 51/54) at about 1/70th of the cost. [Write-up on Medium](https://medium.com/@bha6kar/vectorless-rag-vs-every-flavour-of-vector-rag-a-head-to-head-on-real-10-ks-85a3f60f5754).
- **[rag-vs-finetune](https://github.com/th3jarvis/rag-vs-finetune)**: a controlled test of fine-tuning against retrieval for financial Q&A. On the same model, retrieval scored 65% and fine-tuning 24%, and the fine-tuned model made up far more answers. The rule I take from it: fine-tune for behaviour, retrieve for knowledge.
- **[mlx-finance-lora](https://github.com/th3jarvis/mlx-finance-lora)**: a config-driven pipeline that fine-tunes nine small models from seven families (Qwen, Llama, Phi-4, Gemma, Mistral, DeepSeek, SmolLM) on Apple Silicon with MLX. Three seeds per model, results with mean and spread, 100% test coverage, and nine adapters published on [Hugging Face](https://huggingface.co/bha6kar).
- **[quillmq](https://github.com/th3jarvis/quillmq)**: a message broker written from scratch in Python asyncio, with work queues, pub/sub, RPC and at-least-once durable delivery over its own TCP protocol. Published on [PyPI](https://pypi.org/project/quillmq/).

#### Now

Fine-tuning Qwen3.5-4B on questions about financial reports and deploying it on Microsoft Foundry. Write-up to follow.

#### Elsewhere

[thejarvis.dev](https://thejarvis.dev) | [Hugging Face](https://huggingface.co/bha6kar) | [LinkedIn](https://www.linkedin.com/in/thejarvis/) | [Medium](https://medium.com/@bha6kar)
