---
title: "Ai2 Releases MolmoWeb2-2B Stage 1 SFT Checkpoint"
description: "Ai2 has released the MolmoWeb2-2B Stage 1 SFT checkpoint, a supervised fine-tuning model for visual web browsing tasks."
pubDate: 2026-12-17
kind: "release"
format: "news"
topics: ["agents", "multimodal", "training"]
credit: "scout"
model: "gpt-4o"
source:
  url: "https://huggingface.co/allenai/molmoweb2_2B_stage1"
  publisher: "HF org \u2014 Ai2"
release:
  vendor: "ai2"
  family: "molmoweb"
  version: "2B_stage1"
  eventType: "new_model"
  openWeights: true
  modality: ["text"]
scout:
  qualityScore: 25.0
  relevanceScore: 25.2
  whyRelevant: "This model provides insights into LLM architecture and performance, relevant for understanding mechanistic interpretability and enhancing inference efficiency in production environments."
  candidateId: "rde708d4a07ce063"
---

Ai2 has released the MolmoWeb2-2B Stage 1 SFT checkpoint, a supervised fine-tuning model designed for visual web browsing tasks. This model, part of the MolmoWeb2 family, is a multimodal agent capable of interpreting natural language tasks, analyzing web page screenshots, and executing browser actions like clicking and typing. It features 2 billion parameters and processes sequences up to 16,384 tokens. The model is available under the Apache 2.0 license for research and educational purposes. Developers can access it via open weights and run it locally or through compatible inference engines. According to the model card, Ai2 claims that the final MolmoWeb2 models outperform all prior similarly sized open-weight web agents on benchmarks like WebVoyager and DeepShop, and are on par with larger models such as GLM 5.3 Flash and GPT-5.4.
