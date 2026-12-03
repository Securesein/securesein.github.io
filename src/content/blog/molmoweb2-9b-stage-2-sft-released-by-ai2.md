---
title: "MolmoWeb2-9B Stage 2 SFT Released by Ai2"
description: "Ai2 releases MolmoWeb2-9B Stage 2 SFT, a multimodal web agent model."
pubDate: 2026-12-03
kind: "release"
format: "news"
topics: ["agents", "multimodal", "training"]
credit: "scout"
model: "gpt-4o"
source:
  url: "https://huggingface.co/allenai/molmoweb2_9B_stage2"
  publisher: "HF org \u2014 Ai2"
release:
  vendor: "ai2"
  family: "molmoweb"
  version: "2_9B_stage2"
  eventType: "new_model"
  openWeights: true
  modality: ["text"]
scout:
  qualityScore: 25.0
  relevanceScore: 21.2
  whyRelevant: "This model provides insights into LLM architecture and performance, relevant for understanding mechanistic interpretability and enhancing inference efficiency in production environments."
  candidateId: "r4880d2ea6584898"
---

The Allen Institute for AI (Ai2) has released the MolmoWeb2-9B Stage 2 SFT, an intermediate training checkpoint for their multimodal web agent model. MolmoWeb2 is designed to automate web browsing tasks by interpreting natural language instructions and interacting with web pages through actions like clicking, typing, and scrolling. This model, which is part of a family available in 4B, 9B, and 27B sizes, is trained on sequences of up to 16,384 tokens. It is released under the Apache 2.0 license for research and educational purposes. The model can be run using open weights and is compatible with inference engines like vLLM and SGLang through an OpenAI-compatible tool-calling endpoint. According to the model card, Ai2 claims that the final RL models in the MolmoWeb2 family outperform all prior similarly sized open-weight web agents on several benchmarks, including WebVoyager and DeepShop, and are on par with models like GLM 5.3 Flash, which are approximately 12 times their size.
