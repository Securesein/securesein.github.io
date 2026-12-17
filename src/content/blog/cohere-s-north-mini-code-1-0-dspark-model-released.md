---
title: "Cohere's North Mini Code 1.0 DSpark Model Released"
description: "Cohere releases North Mini Code 1.0 DSpark, a speculative drafter model."
pubDate: 2026-12-17
kind: "release"
format: "news"
topics: ["llms", "inference"]
credit: "scout"
model: "gpt-4o"
source:
  url: "https://huggingface.co/CohereLabs/North-Mini-Code-1.0-dspark"
  publisher: "HF org \u2014 Cohere"
release:
  vendor: "cohere"
  family: "North-Mini-Code"
  version: "1.0"
  eventType: "new_model"
  openWeights: true
  modality: ["text"]
scout:
  qualityScore: 25.0
  relevanceScore: 21.2
  whyRelevant: "This release provides insights into LLM architecture and performance, relevant for understanding mechanistic interpretability and deploying models effectively."
  candidateId: "r14ec6156a00823c"
---

Cohere has released the North Mini Code 1.0 DSpark, an all-SWA speculative drafter model designed for text generation. This model features five sequential transformer layers with a 4,096-token sliding attention window, a seven-token draft block, and a rank-256 recurrent head, boasting a compact 32,000-token output vocabulary. The model can be served alongside the target model for text generation, reusing the target's input embeddings and tokenizer. It can be deployed locally using vLLM with specific configurations, as no inference provider currently supports it. According to the model card, Cohere claims the model is compact and efficient, with a model size of 0.4 billion parameters and utilizing a tensor type of I64 and BF16.
