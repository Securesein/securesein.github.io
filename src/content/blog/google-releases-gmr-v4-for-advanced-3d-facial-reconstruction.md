---
title: "Google Releases GMR v4 for Advanced 3D Facial Reconstruction"
description: "Google has launched the GMR v4, a 3D facial parameter regressor for the GNM v4.0 head model."
pubDate: 2026-12-24
kind: "release"
format: "news"
topics: ["multimodal", "deep-learning", "inference"]
credit: "scout"
model: "gpt-4o"
source:
  url: "https://huggingface.co/google/gmr-v4"
  publisher: "HF org \u2014 Google (Gemma)"
release:
  vendor: "google"
  family: "gmr"
  version: "v4"
  eventType: "new_model"
  openWeights: false
  modality: ["text"]
scout:
  qualityScore: 25.0
  relevanceScore: 21.2
  whyRelevant: "This item provides insights into the architecture and performance of LLMs, relevant for understanding mechanistic interpretability and deployment in production."
  candidateId: "rbbaaf71e7df13e7"
---

The GMR v4, developed by Google, is a Vision Transformer (ViT) network designed to predict 3D GNM head parameters from a single cropped RGB face image. This model, featuring a TIPSv2 pre-trained ViT-L image encoder, outputs identity, expression, per-joint rotations, and camera-space root translation, feeding directly into the GNM v4.0 parametric head model for high-fidelity 3D facial reconstruction and tracking. Exported as a TFLite model with a static batch size of 1, it is approximately 1.87 GB in size and is available for offline fitting. The model can be run locally or downloaded from various sources such as Hugging Face or Kaggle. According to Google, the GMR v4 is intended for computer vision and graphics researchers, machine learning engineers, and developers working on 3D avatars and facial animation, with explicit exclusions for biometric surveillance and medical diagnostics. The model was evaluated on a balanced multi-view studio set, with a mean 3D reconstruction error of 6.00 mm root-aligned Mean Per-Vertex Error (MPVE), indicating its robustness across diverse demographic groups.
