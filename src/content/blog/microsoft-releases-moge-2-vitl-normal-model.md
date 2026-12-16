---
title: "Microsoft Releases MoGe-2-ViTL-Normal Model"
description: "Microsoft has released the MoGe-2-ViTL-Normal model with pretrained weights."
pubDate: 2026-12-16
kind: "release"
format: "news"
topics: ["deep-learning", "multimodal", "training"]
credit: "scout"
model: "gpt-4o"
source:
  url: "https://huggingface.co/microsoft/moge-2-vitl-normal"
  publisher: "HF org \u2014 Microsoft (Phi)"
release:
  vendor: "microsoft"
  family: "moge"
  version: "2-vitl-normal"
  eventType: "new_model"
  openWeights: true
  modality: ["text"]
scout:
  qualityScore: 25.0
  relevanceScore: 21.2
  whyRelevant: "This model's open-weight architecture allows for local inference and exploration of LLM mechanisms, relevant for understanding internal workings and enhancing security."
  candidateId: "r205280b3150839b"
---

The MoGe-2-ViTL-Normal model from Microsoft has been released with pretrained weights available on Hugging Face. This model is designed for multimodal applications, leveraging a mixture of publicly available datasets such as Waymo Open Dataset, Argoverse 2, and others. The model weights are distributed under the Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License, while the source code is under the MIT License, except for the DINOv2 modules, which are under the Apache License 2.0. Users can access the model weights through the Hugging Face platform, but the model is not currently deployed by any inference provider. According to the repository, users must comply with the non-commercial terms of the upstream datasets used in training the model.
