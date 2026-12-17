---
title: "Ai2 Releases MolmoWeb2-2B for Visual Web Browsing"
description: "Ai2 has launched MolmoWeb2-2B, a 2B parameter visual web browsing agent."
pubDate: 2026-12-17
kind: "release"
format: "news"
topics: ["agents", "multimodal", "reinforcement-learning"]
credit: "scout"
model: "gpt-4o"
source:
  url: "https://huggingface.co/allenai/molmoweb2_2B"
  publisher: "HF org \u2014 Ai2"
release:
  vendor: "ai2"
  family: "molmoweb"
  version: "2B"
  eventType: "new_model"
  openWeights: true
  modality: ["text"]
scout:
  qualityScore: 25.0
  relevanceScore: 25.2
  whyRelevant: "This model provides open weights for exploring LLM internals and enhancing mechanistic interpretability, relevant for security and inference efficiency research."
  candidateId: "re20120cae5a0ac5"
---

Ai2 has launched MolmoWeb2-2B, a 2B parameter visual web browsing agent designed to execute tasks by interpreting natural language instructions and analyzing webpage screenshots. This model, part of the MolmoWeb2 family, supports multimodal tasks and is equipped with a context window of 16,384 tokens. It can perform browser actions such as clicking, typing, and scrolling, available under an Apache 2.0 license. The model is accessible through open weights and can be run locally or served via vLLM, supporting OpenAI-compatible tool-calling endpoints. According to Ai2, MolmoWeb2-2B outperforms all prior similarly sized open-weight web agents on benchmarks like WebVoyager and Online-Mind2Web, and it matches the performance of GLM 5.3 Flash, a model roughly 12 times its size. The model's training involved supervised fine-tuning and online reinforcement learning, emphasizing its capability as a specialized agent for web browsing tasks.
