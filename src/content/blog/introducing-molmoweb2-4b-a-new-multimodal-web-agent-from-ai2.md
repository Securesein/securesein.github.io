---
title: "Introducing MolmoWeb2-4B: A New Multimodal Web Agent from Ai2"
description: "Ai2 releases MolmoWeb2-4B, a multimodal web agent designed for autonomous web browsing tasks."
pubDate: 2026-12-02
kind: "release"
format: "news"
topics: ["agents", "multimodal", "reinforcement-learning"]
credit: "scout"
model: "gpt-4o"
source:
  url: "https://huggingface.co/allenai/molmoweb2_4B"
  publisher: "HF org \u2014 Ai2"
release:
  vendor: "ai2"
  family: "molmoweb"
  version: "2_4B"
  eventType: "new_model"
  openWeights: true
  modality: ["text"]
scout:
  qualityScore: 25.0
  relevanceScore: 21.2
  whyRelevant: "This model provides insights into LLM architecture and performance, relevant for understanding mechanistic interpretability and deploying models effectively in production."
  candidateId: "r1a43b492f1dc712"
---

Ai2 has released MolmoWeb2-4B, the final reinforcement learning model at the 4B size, part of the MolmoWeb2 family of fully open multimodal web agents. This model is designed to act as a visual web browsing agent, capable of interpreting natural language tasks, analyzing webpage screenshots, and performing browser actions like clicking, typing, and scrolling until the task is completed. It features 4 billion parameters and supports sequences up to 16,384 tokens, licensed under Apache 2.0 for research and educational use. You can run MolmoWeb2-4B locally using vLLM or serve it through an OpenAI-compatible endpoint. Ai2 claims that MolmoWeb2-4B outperforms all prior similarly sized open-weight web agents on benchmarks like WebVoyager and Online-Mind2Web, and matches the performance of larger models such as GLM 5.3 Flash and GPT-5.4, according to the model card. The release includes open weights, training data, and code, emphasizing Ai2's commitment to open science.
