---
permalink: /
title: "About me"
excerpt: "About me"
author_profile: true
redirect_from:
  - /about/
  - /about.html
---

I'm a Computer Science PhD student at [the DSE Lab](https://dse.cse.msu.edu/) of Michigan State University, co-advised by [Prof. Jiliang Tang](https://www.cse.msu.edu/~tangjili/) and [Prof. Yue Xing](https://sites.google.com/site/xingyuecuhk/).

If you'd like to get in touch, feel free to email me at linyupin \[#at#\] msu \[#dot#\] edu.

## Research Area

My research centers on understanding how large language models, and LLM-based agents built on top of them, actually behave internally, and on using that understanding to make them more transparent, safer, and more efficient.

**Interpretability of Large Language Models (LLMs)**: investigating the internal mechanisms underlying specific model behaviors, such as the dynamics of retrieval heads, structural patterns within attention representations, and how fine-tuning reshapes model behavior at the circuit level.

**Safety in LLMs**: applying this mechanistic understanding to safety problems, such as explaining why certain jailbreak attacks succeed, and developing methods to monitor, control, or selectively reverse safety-relevant behaviors.

**Design and Optimization of LLM-based Agents**: extending this understanding to agentic systems, such as characterizing how core capabilities like memory management shape agent behavior over time, and building techniques to improve agent reliability and efficiency.

## Education

* **Ph.D.** in Computer Science (2023-Present)
  * Michigan State University (MSU)
  * **Advisor**: [Professor Jiliang Tang](https://www.cse.msu.edu/~tangjili/), [Professor Yue Xing](https://sites.google.com/site/xingyuecuhk/)
  * **Research Area**: Trustworthy AI

* **M.S.** in Electronic and Computer Engineering (2022-2023)
  * University of Massachusetts, Amherst (UMass Amherst)
  * **Advisor**: [Professor Tongping Liu](https://people.umass.edu/tongping/index.html)
  * **Research Area**: Machine Learning System

* **B.Eng.** in Information Security (2017-2021)
  * University of Electronic and Science Technology of China (UESTC)

## Publications and Preprints

> \*: Equal contribution

* Xunlei Qian, Yingqian Cui, **Yuping Lin**, Jun Wu, Yue Xing. *Detecting Unseen Jailbreak Sources: A Multi-Source Conformal Detection Perspective*. **Preprint** [[arXiv](https://arxiv.org/abs/2610.09167)].
* Hang Li\*, Fedor Filippov\*, **Yuping Lin**, Pengfei He, Kaiqi Yang, Yucheng Chu, Yingqian Cui, Hui Liu, Jiliang Tang. *“\*\*Important\*\* You should give me full credits!”: Exploring Prompt Injection Attacks on LLM-Based Automatic Grading Systems*. **EMNLP 2026 Findings** [[Proceedings](https://aclanthology.org/2026.findings-emnlp.2024/)][[arXiv](https://arxiv.org/abs/2606.03090)].
* **Yuping Lin**, Jiayuan Ding, Yue Xing, Pengfei He, Jiliang Tang, Subhabrata Mukherjee. *A Simple Plug-in for Improving Eviction-Based KV Cache Compression*. **Preprint** [[arXiv](https://arxiv.org/abs/2605.23258)].
  * *Recovers reconstructable value information that binary KV cache eviction would otherwise discard, improving the quality memory trade-off under tight cache budgets.*
* **Yuping Lin**, Pengfei He, Yue Xing, Yingqian Cui, Jiayuan Ding, Subhabrata Mukherjee, Hui Liu, Zhen Xiang. *Crafting Reversible SFT Behaviors in Large Language Models*. **NeurIPS 2026** [[arXiv](https://arxiv.org/abs/2605.06632)].
  * *Localizes SFT induced behaviors into sparse, causally necessary subnetworks that can be selectively suppressed or restored at inference time without modifying model weights.*
* Weiyi He, **Yuping Lin**, Jiliang Tang, Yue Xing. *Efficient LLM Adversarial Training via Low-Rank Defense and Circuit-Guided Surrogates*. **Preprint** [[arXiv](https://arxiv.org/abs/2607.28959)].
* **Yuping Lin**, Zitao Li, Yue Xing, Pengfei He, Yingqian Cui, Yaliang Li, Bolin Ding, Jingren Zhou, Jiliang Tang. *Retrieval Heads are Dynamic*. **ACL 2026 (Main)** [[Proceedings](https://aclanthology.org/2026.acl-long.715/)][[arXiv](https://arxiv.org/abs/2602.11162)].
  * *Shows that retrieval heads vary dynamically across generation timesteps and are linked to a predictive planning signal in the model's hidden states.*
* Zidi Xiong\*, **Yuping Lin**\*, Wenya Xie\*, Pengfei He, Zirui Liu, Jiliang Tang, Himabindu Lakkaraju, Zhen Xiang. *How Memory Management Impacts LLM Agents: An Empirical Study of Experience-Following Behavior*. **ACL 2026 (Main, <span style="color:red;">Oral</span>)** [[Proceedings](https://aclanthology.org/2026.acl-long.27/)][[arXiv](https://arxiv.org/abs/2505.16067)].
  * *An empirical study showing that LLM agents exhibit an experience following property, and how memory addition and deletion choices shape long term agent performance.*
* Tai-Quan Peng, Kaiqi Yang, Sanguk Lee, Hang Li, Yucheng Chu, **Yuping Lin**, Hui Liu. *Beyond partisan leaning: A comparative analysis of political bias in large language models*. **Journal of Information Technology & Politics 2026** [[Journal](https://www.tandfonline.com/doi/full/10.1080/19331681.2026.2646990)][[arXiv](https://arxiv.org/abs/2412.16746)]
* Shenglai Zeng, Jiankun Zhang, Bingheng Li, **Yuping Lin**, Tianqi Zheng, Dante Everaert, Hanqing Lu, Hui Liu, Yue Xing, Monica Xiao Cheng, Jiliang Tang. *Towards Knowledge Checking in Retrieval-augmented Generation: A Representation Perspective*. **NAACL 2025 (Main)** [[Proceedings](https://aclanthology.org/2025.naacl-long.151/)][[arXiv](https://arxiv.org/abs/2411.14572)]
* Yingqian Cui, Jie Ren, **Yuping Lin**, Han Xu, Pengfei He, Yue Xing, Lingjuan Lyu, Wenqi Fan, Hui Liu, Jiliang Tang. *FT-Shield: A Watermark Against Unauthorized Fine-tuning in Text-to-Image Diffusion Models*. **SIGKDD Explorations Newsletter 2025** [[Newsletter](https://dl.acm.org/doi/abs/10.1145/3715073.3715080)][[arXiv](https://arxiv.org/abs/2310.02401)]
* Pengfei He, **Yuping Lin**, Shen Dong, Han Xu, Yue Xing, Hui Liu. *Red-Teaming LLM Multi-Agent Systems via Communication Attacks*. **ACL 2025 (Findings)** [[Proceedings](https://aclanthology.org/2025.findings-acl.349/)][[arXiv](https://arxiv.org/abs/2502.14847)]
* **Yuping Lin**\*, Pengfei He\*, Han Xu, Yue Xing, Makoto Yamada, Hui Liu, Jiliang Tang. *Towards Understanding Jailbreak Attacks in LLMs: A Representation Space Analysis*. **EMNLP 2024 (Main)** [[Proceedings](https://aclanthology.org/2024.emnlp-main.401/)][[arXiv](https://arxiv.org/abs/2406.10794)].
  * *A representation space analysis showing that successful jailbreaks shift the representation of harmful prompts toward the region occupied by harmless ones.*
<!-- [[Code](https://github.com/yuplin2333/representation-space-jailbreak)] -->

## Talks

* *Actionable Interpretability: Attribution and Control in LLMs and LLM Agents*, Oct 27, 2026. CSCI 8000 (Host: Dr. Zhen Xiang), **University of Georgia** [[Keynote](/files/talk-uga-20261027.pdf)]

## Internships

* Summer 2026, **Applied Scientist Intern**, Amazon
  * Worked on the research of a causal diagnosis framework for Agent failure attribution.
* Spring 2026, **Intern**, Hippocratic AI
  * Worked on the research of KV Cache Management in LLMs.
  * Worked on the development of a hybrid agentic RAG system.
* Summer 2025, **Research Intern**, Alibaba
  * Worked on the research of Long-Context processing in LLM Agents.
  * Developed an open-source MCP toolkit for LLM Agent Long-Context handling. [[PyPI](https://pypi.org/project/mcp-long-context-reader/)] [[GitHub](https://github.com/yuplin2333/mcp-long-context-reader)]

## Service

* Reviewer for **IEEE Transaction on Knowledge and Data Engineering (TKDE)**
* Reviewer for **ARR Aug 2026**
* Reviewer for **ARR May 2026**
* Reviewer for **NeurIPS 2026**
* Reviewer for **ICML 2026 Workshop on Mech Interp**
* Reviewer for **ARR January 2026**
  * Emergency Reviewer for **ARR January 2026**
* Reviewer for **Computational Linguistics**, 2025
* Reviewer for **ARR October 2025**

## Teaching

* Spring 2025, **Teaching Assistant**, CSE 335 Object-oriented Software Development
* Fall 2024, **Teaching Assistant**, CSE 482 Big Data Analysis
