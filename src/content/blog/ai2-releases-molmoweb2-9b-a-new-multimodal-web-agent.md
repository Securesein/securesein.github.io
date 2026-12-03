---
title: "Ai2 Releases MolmoWeb2-9B: A New Multimodal Web Agent"
description: "Ai2 unveils MolmoWeb2-9B, a powerful open multimodal web agent."
pubDate: 2026-12-03
kind: "release"
format: "news"
topics: ["agents", "multimodal", "reinforcement-learning"]
credit: "scout"
model: "gpt-4o"
source:
  url: "https://huggingface.co/allenai/molmoweb2_9B"
  publisher: "HF org \u2014 Ai2"
release:
  vendor: "ai2"
  family: "molmoweb"
  version: "2_9B"
  eventType: "new_model"
  openWeights: true
  modality: ["text"]
scout:
  qualityScore: 25.0
  relevanceScore: 21.2
  whyRelevant: "This model provides insights into LLM architecture and performance, relevant for understanding mechanistic interpretability and enhancing inference efficiency in production environments."
  candidateId: "r5ab3e7398434bb6"
---

Ai2 has released MolmoWeb2-9B, the final reinforcement learning (RL) model in their MolmoWeb2 family, designed as a visual web browsing agent. This 9B parameter model processes tasks in natural language, analyzes a screenshot of the current page, and determines the next browser action, such as clicking or typing, continuing until the task is completed. The model is available under an Apache 2.0 license and can be accessed through open weights, making it deployable via APIs and local runtimes. According to the model card, MolmoWeb2-9B outperforms all prior similarly sized open-weight web agents evaluated on benchmarks like WebVoyager and DeepShop, and is comparable to models like GLM 5.3 Flash, which is roughly 12 times its size. This release emphasizes Ai2's commitment to open science, providing not just the model but also the training data, data-generation pipeline, and training code for further research and development.
