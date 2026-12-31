---
title: "Tencent Releases Joi C1-Avatar for Real-Time Streaming Avatars"
description: "Tencent has launched the Joi C1-Avatar, a model for real-time streaming avatars on consumer GPUs."
pubDate: 2026-12-31
kind: "release"
format: "news"
topics: ["multimodal", "inference", "generative-ai"]
credit: "scout"
model: "gpt-4o"
source:
  url: "https://huggingface.co/tencent/Joi-C1-Avatar"
  publisher: "HF org \u2014 Tencent (Hunyuan)"
release:
  vendor: "tencent"
  family: "Joi-C1"
  version: "Avatar"
  eventType: "new_model"
  openWeights: false
  modality: ["text"]
scout:
  qualityScore: 25.0
  relevanceScore: 21.2
  whyRelevant: "This model's open weights and architecture provide insights into LLM mechanisms, aiding research in interpretability, security, and efficient inference."
  candidateId: "rc4cc4ab0bbbd052"
---

Tencent has released the Joi C1-Avatar, a new model designed for real-time streaming avatars on consumer GPUs such as the RTX 4090 and RTX 50-series with at least 16 GB VRAM. The model features a Turbo 44-layer H3 LipSync backbone and a TAEH3 lightweight video decoder, supporting real-time lip-synced streaming and long-horizon live sessions from a single portrait, speech, and optional motion prompts. It runs on a single consumer GPU with low-latency startup and live speech/prompt updates, with open-source weights available for local runtimes. According to the model card, Tencent claims that the model offers expressive lip-sync and multi-style fidelity across photorealistic portraits, 3D/anime avatars, and stylized pets, maintaining stability without drift through causal KV-cache anchoring. The model is available under an Apache License 2.0, with specific licensing requirements for the H3-derived weights.
