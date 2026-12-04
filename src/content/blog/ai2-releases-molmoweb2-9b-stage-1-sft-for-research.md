---
title: "Ai2 Releases MolmoWeb2-9B Stage 1 SFT for Research"
description: "Ai2 has released the MolmoWeb2-9B Stage 1 SFT model, a multimodal web agent designed for visual web browsing tasks."
pubDate: 2026-12-04
kind: "release"
format: "news"
topics: ["agents", "multimodal", "training"]
credit: "scout"
model: "gpt-4o"
source:
  url: "https://huggingface.co/allenai/molmoweb2_9B_stage1"
  publisher: "HF org \u2014 Ai2"
release:
  vendor: "ai2"
  family: "molmoweb"
  version: "2_9B_stage1"
  eventType: "new_model"
  openWeights: true
  modality: ["text"]
scout:
  qualityScore: 25.0
  relevanceScore: 21.2
  whyRelevant: "This model provides insights into LLM architecture and performance, relevant for understanding mechanistic interpretability and enhancing inference efficiency in production settings."
  candidateId: "rc153880fffb998e"
---

Ai2 has released the MolmoWeb2-9B Stage 1 SFT model, a multimodal web agent designed for visual web browsing tasks. This 9B parameter model, part of the MolmoWeb2 family, is trained to interpret natural language tasks, analyze webpage screenshots, and execute browser actions like clicking and typing. It is licensed under Apache 2.0 and is intended for research and educational purposes. The model can be run locally with open weights and is compatible with OpenAI-compatible tool-calling endpoints using Qwen's tool-call parser. According to Ai2, the MolmoWeb2 models outperform all prior similarly sized open-weight web agents evaluated on benchmarks such as WebVoyager and Online-Mind2Web. The release includes the model, data, data-generation pipeline, training code, and a technical report to facilitate further research and customization.
