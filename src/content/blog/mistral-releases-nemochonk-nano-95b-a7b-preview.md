---
title: "Mistral Releases NemoChonk-Nano-95B-A7B Preview"
description: "Mistral unveils the NemoChonk-Nano-95B-A7B Preview, a multimodal AI model with a 1M-token context window."
pubDate: 2026-12-18
kind: "release"
format: "news"
topics: ["llms", "multimodal", "inference"]
credit: "scout"
model: "gpt-4o"
source:
  url: "https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview"
  publisher: "HF org \u2014 Mistral"
release:
  vendor: "mistral"
  family: "NemoChonk"
  version: "Nano-95B-A7B-Preview"
  eventType: "new_model"
  openWeights: true
  modality: ["text"]
scout:
  qualityScore: 25.0
  relevanceScore: 21.2
  whyRelevant: "This release provides insights into LLM architecture and performance, relevant for understanding mechanistic interpretability and deploying models effectively."
  candidateId: "r77660f68045e7fe"
---

Mistral has released the NemoChonk-Nano-95B-A7B Preview, a new entry in the NemoChonk family designed for high-volume production workloads. This model features 95.2 billion total parameters with 6.7 billion active parameters, allowing it to run efficiently on a single H100 or H200 GPU. It supports a 1M-token context window, making it suitable for long documents and extended agentic sessions, and accepts multimodal input, processing both text and images to produce text outputs. The model is available under the Mistral 5 Ecosystem Open-Weight License, and it can be run locally or through Mistral's maintained vLLM fork, which includes all necessary model implementations and kernels. According to the model card, Mistral 5 Nano Preview offers frontier-class intelligence with a small GPU footprint, making it ideal for tasks like chat, code generation, summarization, and translation across 50 languages. The model's reasoning effort is tunable, allowing users to balance accuracy and response time according to their needs.
