---
title: "Allen Institute for AI Launches Molmo3-8B for Advanced Vision-Language Tasks"
description: "Allen Institute for AI releases Molmo3-8B, a vision-language model for spatial and 3D understanding."
pubDate: 2026-12-10
kind: "release"
format: "news"
topics: ["multimodal", "deep-learning", "reasoning"]
credit: "scout"
model: "gpt-4o"
source:
  url: "https://huggingface.co/allenai/Molmo3-8B"
  publisher: "HF org \u2014 Ai2"
release:
  vendor: "ai2"
  family: "Molmo"
  version: "3-8B"
  eventType: "new_model"
  openWeights: true
  modality: ["text"]
scout:
  qualityScore: 25.0
  relevanceScore: 21.2
  whyRelevant: "Molmo3-8B's open-weight model facilitates local inference and exploration of LLM mechanisms, relevant for understanding internal workings and enhancing security."
  candidateId: "r13accc38e3715ca"
---

The Allen Institute for AI (Ai2) has released Molmo3-8B, a new model in the Molmo3 family, designed for advanced vision-language tasks, including spatial and 3D understanding. Molmo3-8B integrates geometric perception, 2D and 3D grounding, spatial reasoning, and embodied reasoning, while maintaining the general image, video, and multi-image capabilities of its predecessor, Molmo2. The model is available for use via the Transformers library with support for trust_remote_code, and can be run locally with PyTorch and CUDA. According to the model card, Molmo3-8B can estimate low-level 3D properties such as camera field of view and metric depth, ground in 2D and 3D, reason about space and actions, and understand images and videos for tasks like QA, captioning, and tracking. The model's weights and processor code are fully open, allowing developers to integrate and experiment with its capabilities.
