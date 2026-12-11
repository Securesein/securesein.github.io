---
title: "Microsoft Releases MoGe-2-ViTs-Normal Model"
description: "Microsoft has released the MoGe-2-ViTs-Normal model with pretrained weights."
pubDate: 2026-12-11
kind: "release"
format: "news"
topics: ["multimodal", "deep-learning", "training"]
credit: "scout"
model: "gpt-4o"
source:
  url: "https://huggingface.co/microsoft/moge-2-vits-normal"
  publisher: "HF org \u2014 Microsoft (Phi)"
release:
  vendor: "microsoft"
  family: "moge-2"
  version: "vits-normal"
  eventType: "new_model"
  openWeights: true
  modality: ["text"]
scout:
  qualityScore: 25.0
  relevanceScore: 21.2
  whyRelevant: "This model provides insights into LLM architecture and inference efficiency, relevant for understanding mechanistic interpretability and deploying models securely in production."
  candidateId: "r6a1addbc4cc5eb5"
---

Microsoft has released the MoGe-2-ViTs-Normal model, now available with pretrained weights on Hugging Face. This model is designed for multimodal tasks and leverages a mixture of publicly available datasets such as Waymo Open Dataset, Argoverse 2, and others, although specific capabilities, size, or context window details are not provided. The model weights are accessible under the Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License, with the source code available under the MIT License, except for DINOv2 modules, which fall under the Apache License 2.0. You can run this model by downloading the weights from Hugging Face, but it is not currently deployed by any inference provider. According to the repository, users must comply with any applicable upstream dataset terms, as the license does not override third-party restrictions.
