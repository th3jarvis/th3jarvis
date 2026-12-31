<h1 align="center">Hi, I'm Bhaskar</h1>

<p align="center">AI leader in London. LLM systems from prototype to production, mostly on Microsoft Azure and Microsoft Foundry.</p>

<p align="center">
  <a href="https://thejarvis.dev">thejarvis.dev</a> &nbsp;|&nbsp;
  <a href="https://medium.com/@bha6kar">Medium</a> &nbsp;|&nbsp;
  <a href="https://huggingface.co/bha6kar">Hugging Face</a> &nbsp;|&nbsp;
  <a href="https://www.linkedin.com/in/thejarvis/">LinkedIn</a>
</p>

<p align="center"><img src="assets/banner.png" width="100%" alt="AI leader: open experiments with code and numbers"></p>

AI leader based in London. I lead teams that take LLM systems from prototype to production, and I have put many of them into production.

Most of that production work has run on Microsoft: Azure Kubernetes Service, Azure OpenAI and Microsoft Foundry. As Head of AI Engineering for UK and Ireland at Kyndryl, I presented our agentic system to the visiting Microsoft team at Kyndryl's Microsoft Hyperscaler Week in Madrid. Before that I was the first machine learning hire in Europe at NBCUniversal, and a lead machine learning engineer at Accenture.

I stay hands-on. I still design, build and ship systems myself, and the pinned repos below are open experiments where I publish the code, the data and the numbers, including the results that went against me. Write-ups are below.

#### Writing

All three are in Data Science Collective on Medium.

- [I fine-tuned a 0.8B model to catch forged receipts and deployed it on Microsoft Foundry](https://medium.com/data-science-collective/i-fine-tuned-a-0-8b-model-to-catch-forged-receipts-and-deployed-it-on-microsoft-foundry-39a74cd4546d)
- [A 0.8B model that answers finance questions with honest probabilities, on Microsoft Foundry](https://medium.com/data-science-collective/a-0-8b-model-that-answers-finance-questions-with-honest-probabilities-on-microsoft-foundry-b91a42543bd1)
- [Vectorless RAG vs every flavour of vector RAG: a head-to-head on real 10-Ks](https://medium.com/data-science-collective/vectorless-rag-vs-every-flavour-of-vector-rag-a-head-to-head-on-real-10-ks-85a3f60f5754)

#### Open experiments

| Repository | Question | Headline result |
| --- | --- | --- |
| [finance-slm-foundry](https://github.com/th3jarvis/finance-slm-foundry) | Can 0.8B models do real finance work, served on Foundry with my own weights? | Forgery macro AUC 0.966 against 0.511 untrained; decisions 81.7% |
| [mlx-finance-lora](https://github.com/th3jarvis/mlx-finance-lora) | How much does LoRA on a Mac help nine small models on finance Q&amp;A? | Perplexity 7.2% to 86.6% lower, three seeds each |
| [rag-bake-off](https://github.com/th3jarvis/rag-bake-off) | Does vectorless PageIndex beat tuned vector RAG on 10-Ks? | 51/54 against 50/54, at about 70 times the cost |
| [rag-vs-finetune](https://github.com/th3jarvis/rag-vs-finetune) | Knowledge in the prompt or in the weights? | Qwen2.5-7B: 65% with RAG, 24% fine-tuned, 6% closed-book |
| [learn-grounding-eval](https://github.com/th3jarvis/learn-grounding-eval) | Does grounding in Microsoft Learn fix answers about Azure? | gpt-6-luna: 54% correct from memory, 100% grounded |

#### Now

Writing up a Qwen3.5-0.8B model distilled on-policy from Qwen3.5-9B for FinQA arithmetic, also served on Microsoft Foundry.
