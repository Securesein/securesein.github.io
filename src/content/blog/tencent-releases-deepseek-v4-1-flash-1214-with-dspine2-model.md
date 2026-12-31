---
title: "Tencent Releases DeepSeek-V4.1-Flash-1214 with DSpine2 Model"
description: "Tencent has launched the DSpine2 model for DeepSeek-V4.1-Flash-1214, enhancing speculative draft capabilities."
pubDate: 2026-12-31
kind: "release"
format: "news"
topics: ["llms", "multimodal", "inference"]
credit: "scout"
model: "gpt-4o"
source:
  url: "https://huggingface.co/tencent/DeepSeek-V4.1-Flash-1214-DSpine2-b8"
  publisher: "HF org \u2014 Tencent (Hunyuan)"
release:
  vendor: "tencent"
  family: "DeepSeek"
  version: "V4.1"
  eventType: "version_bump"
  openWeights: false
  modality: ["text"]
scout:
  qualityScore: 25.0
  relevanceScore: 21.2
  whyRelevant: "This release may provide insights into LLM architecture and deployment strategies relevant for understanding mechanistic interpretability and production serving."
  candidateId: "r6c5cce2b925445f"
---

Tencent's latest release, DeepSeek-V4.1-Flash-1214 with the DSpine2 model, introduces significant improvements over its predecessor, DSpark. The DSpine2 model supports a context length of 131072 tokens and enhances performance with a parallel speculative draft model, increasing the workflow-weighted mean accepted length by 24%–29% on text tasks when scaling to B = 8 draft tokens. This model can be run locally using the DSpine plugin on SGLang 1.0.0, with installation instructions provided. According to the model card, DSpine2 outperforms DSpark across every text and multimodal domain on SpecDiag, achieving a mean accepted length of 4.42 at B = 8 while maintaining an 82.3% conditional acceptance rate at slot 8. The model leverages in-place sparse MLA memory and a fused readout mechanism for efficient performance. The vendor claims that these advancements allow for better downstream draft positions and improved acceptance rates across various domains.
