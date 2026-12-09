---
title: "Tencent's Hy-Embodied-Apexio-1.0-nano-hy05: A New Era in Robotics AI"
description: "Tencent releases Hy-Embodied-Apexio-1.0-nano-hy05, a pre-trained PerAction core for robotics."
pubDate: 2026-12-09
kind: "release"
format: "news"
topics: ["agents", "multimodal", "training"]
credit: "scout"
model: "gpt-4o"
source:
  url: "https://huggingface.co/tencent/Hy-Embodied-Apexio-1.0-nano-hy05"
  publisher: "HF org \u2014 Tencent (Hunyuan)"
release:
  vendor: "tencent"
  family: "Hy-Embodied-Apexio"
  version: "1.0-nano-hy05"
  eventType: "new_model"
  openWeights: true
  modality: ["text"]
scout:
  qualityScore: 0.0
  relevanceScore: 21.2
  whyRelevant: "This model may provide insights into LLM architecture and deployment strategies, relevant for understanding mechanistic interpretability and production serving."
  candidateId: "r47202544a7892e4"
---

Tencent has released the Hy-Embodied-Apexio-1.0-nano-hy05, a pre-trained PerAction core from the Hy-Embodied-Apexio-1.0 family, designed for interactive operations in robotics. This model is a nano tier with 0.47 billion PerAction parameters, leveraging a Mixture-of-Transformers architecture with a width of 768 and depth of 16, and is used as a starting point for post-training on target robots. It supports a 100-D whole-body pose100 state–action space and can be run locally using the apexio-peraction package, with weights available on Hugging Face. According to the model card, Tencent claims that the model offers efficient performance with an action latency of 7.8 ms, making it suitable for real-time applications. The model is released under the Apache-2.0 license and is subject to the Tencent HY Community License, with some restrictions in certain regions.
