---
title: "Tencent Releases Hy-Embodied-Apexio-1.0-nano-umt5"
description: "Tencent unveils the Hy-Embodied-Apexio-1.0-nano-umt5, a new model for interactive operations."
pubDate: 2026-12-09
kind: "release"
format: "news"
topics: ["agents", "multimodal", "training"]
credit: "scout"
model: "gpt-4o"
source:
  url: "https://huggingface.co/tencent/Hy-Embodied-Apexio-1.0-nano-umt5"
  publisher: "HF org \u2014 Tencent (Hunyuan)"
release:
  vendor: "tencent"
  family: "Hy-Embodied-Apexio"
  version: "1.0-nano-umt5"
  eventType: "new_model"
  openWeights: true
  modality: ["text"]
scout:
  qualityScore: 25.0
  relevanceScore: 21.2
  whyRelevant: "This model provides insights into LLM architecture and performance, relevant for understanding mechanistic interpretability and deploying efficient inference in production."
  candidateId: "re1e24315ef5e6b5"
---

Tencent has released the Hy-Embodied-Apexio-1.0-nano-umt5, a pre-trained PerAction core of the Hy-Embodied-Apexio-1.0 model designed for interactive operations. This nano-tier model, featuring a UMT5-small-trim32k Cognition-Sys1, is equipped with a Mixture-of-Transformers architecture comprising 0.47 billion PerAction parameters. It operates within a 100-D whole-body pose100 state–action space and is intended as a starting point for post-training on target robots. Developers can run this model using the API provided by Tencent on Hugging Face, with options for local runtimes. According to the model card, Tencent claims that the Hy-Embodied-Apexio-1.0-nano-umt5 offers a sophisticated framework for slicing and post-training on specific robotic embodiments, leveraging a depth-2 Perceiver pool for instruction processing. The model is available under the Apache-2.0 license, with its Cognition-Sys1 component based on a trimmed UMT5-small encoder.
