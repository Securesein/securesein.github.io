---
title: "Microsoft Releases MoGe-4D for Advanced 4D Reconstruction"
description: "Microsoft has launched MoGe-4D, a model for dense 4D reconstruction and tracking."
pubDate: 2026-12-30
kind: "release"
format: "news"
topics: ["multimodal", "deep-learning", "inference"]
credit: "scout"
model: "gpt-4o"
source:
  url: "https://huggingface.co/microsoft/MoGe-4D"
  publisher: "HF org \u2014 Microsoft (Phi)"
release:
  vendor: "microsoft"
  family: "MoGe"
  version: "4D"
  eventType: "new_model"
  openWeights: false
  modality: ["text"]
scout:
  qualityScore: 25.0
  relevanceScore: 21.2
  whyRelevant: "MoGe-4D's open-weight model provides insights into LLM mechanisms, aiding research on interpretability, security, and efficient reasoning in production environments."
  candidateId: "r524658ab331b0ef"
---

Microsoft has introduced MoGe-4D, a model designed for dense 4D reconstruction and tracking from RGB videos or unordered image collections. This model estimates metric 3D geometry, camera parameters, and dense 3D trajectories, and it is built with a DINOv2-initialized context encoder. The model comprises 1 billion parameters and uses F16 tensor type. MoGe-4D is available for use through a Python API and CLI examples provided in the GitHub repository, with weights licensed under CC BY-NC 4.0. According to the model card, Microsoft claims that MoGe-4D offers robust performance in estimating 3D geometry and trajectories, though specific performance metrics are not detailed in the source.
