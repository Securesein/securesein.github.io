---
title: "SamudrACE2-CM4: A New Climate Emulator from Ai2"
description: "Ai2 releases SamudrACE2-CM4, a new climate emulator model."
pubDate: 2026-12-17
kind: "release"
format: "news"
topics: ["deep-learning", "inference"]
credit: "scout"
model: "gpt-4o"
source:
  url: "https://huggingface.co/allenai/SamudrACE2-CM4"
  publisher: "HF org \u2014 Ai2"
release:
  vendor: "ai2"
  family: "SamudrACE"
  version: "2-CM4"
  eventType: "new_model"
  openWeights: true
  modality: ["text"]
scout:
  qualityScore: 25.0
  relevanceScore: 25.2
  whyRelevant: "This model release provides insights into LLM architecture and performance, relevant for understanding mechanistic interpretability and deploying models effectively."
  candidateId: "rb4cba2614375337"
---

Ai2 has released SamudrACE2-CM4, a coupled atmosphere–ocean–sea-ice emulator based on GFDL's Climate Model v4 (CM4.0) designed to simulate atmospheric variability from days to centuries. This model is a part of the ACE family and is intended for research and educational use under the Apache 2.0 license. It requires fme version 2026.12.0 or later and can be run locally by downloading the repository from Hugging Face. The model is trained on CM4.0 pre-industrial control and 1%-per-year increasing-CO₂ simulations, among others, and according to the model card, it is not suitable for operational climate predictions. The model runs on a single GPU and provides initial conditions, forcing data, and inference configurations for different scenarios, making it accessible for detailed climate studies.
