---
title: "Allen Institute for AI Releases Molmo3-4B Vision-Language Model"
description: "The Allen Institute for AI has launched Molmo3-4B, a fully open vision-language model."
pubDate: 2026-12-10
kind: "release"
format: "news"
topics: ["multimodal", "reasoning", "deep-learning"]
credit: "scout"
model: "gpt-4o"
source:
  url: "https://huggingface.co/allenai/Molmo3-4B"
  publisher: "HF org \u2014 Ai2"
release:
  vendor: "ai2"
  family: "Molmo"
  version: "3-4B"
  eventType: "new_model"
  openWeights: true
  modality: ["text"]
scout:
  qualityScore: 0.0
  relevanceScore: 21.2
  whyRelevant: "Molmo3-4B's open-weight model provides insights into LLM internals and mechanistic interpretability, relevant for understanding security and inference efficiency in production."
  candidateId: "rd0c075d99458178"
---

The Allen Institute for AI (Ai2) has released Molmo3-4B, a new vision-language model designed for spatial and 3D understanding and grounding. Molmo3-4B can estimate low-level 3D properties such as camera field of view and metric depth, ground in 2D and 3D using segmentation masks and bounding boxes, reason about space and actions, and understand images, videos, and multiple images for tasks like QA and captioning. This model is available to run with Transformers through trust_remote_code, with model and processor code accessible alongside the weights. OpenAI claims that Molmo3-4B integrates geometric perception and spatial reasoning while maintaining general image and video capabilities. The model supports a variety of grounding types, including points, 3D points, and segmentation, and is designed to work with publicly available datasets and new datasets that Ai2 plans to release.
