### Hi, I'm Bhaskar

AI leader based in London. I lead teams that take LLM systems from prototype to production, and I have put many of them into production. Alongside that I run open experiments on retrieval, fine-tuning and deployment, and publish the code, the data and the numbers, including the results that went against me.

#### Recent work

- **[rag-bake-off](https://github.com/th3jarvis/rag-bake-off)**: ten RAG pipelines on real 10-K filings (Apple, Berkshire Hathaway, AMD, Boeing), 54 questions each. A tuned vector baseline matched vectorless PageIndex, 50/54 against 51/54, at about 1/70th of the cost. [Write-up on Medium](https://medium.com/@bha6kar/vectorless-rag-vs-every-flavour-of-vector-rag-a-head-to-head-on-real-10-ks-85a3f60f5754).
- **[rag-vs-finetune](https://github.com/th3jarvis/rag-vs-finetune)**: should knowledge go in the weights or the prompt? On held-out finance questions, Qwen2.5-7B scored 65% with retrieval and 24% when fine-tuned on the same documents, and the fine-tuned model invented answers far more often.
- **[mlx-finance-lora](https://github.com/th3jarvis/mlx-finance-lora)**: LoRA fine-tuning of nine small models (Qwen, Llama, Phi-4, Gemma, Mistral, DeepSeek, SmolLM) on Apple Silicon with MLX, three seeds each. The adapters are on [Hugging Face](https://huggingface.co/bha6kar).
- **[quillmq](https://github.com/th3jarvis/quillmq)**: a single-node message broker written from scratch in Python asyncio, with work queues, pub/sub, RPC and durable delivery. On [PyPI](https://pypi.org/project/quillmq/).

#### Now

Fine-tuning Qwen3.5-4B on questions about financial reports and deploying it on Microsoft Foundry. Write-up to follow.

#### Elsewhere

[thejarvis.dev](https://thejarvis.dev) | [Hugging Face](https://huggingface.co/bha6kar) | [LinkedIn](https://www.linkedin.com/in/thejarvis/) | [Medium](https://medium.com/@bha6kar)
