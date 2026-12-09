---
title: "Google Releases Magenta RealTime 3 for Real-Time Music Generation"
description: "Google DeepMind has launched Magenta RealTime 3, an advanced model for real-time, on-device music audio accompaniment."
pubDate: 2026-12-09
kind: "release"
format: "news"
topics: ["multimodal", "generative-ai", "deep-learning"]
credit: "scout"
model: "gpt-4o"
source:
  url: "https://huggingface.co/google/magenta-realtime-3"
  publisher: "HF org \u2014 Google (Gemma)"
release:
  vendor: "google"
  family: "magenta"
  version: "3"
  eventType: "new_model"
  openWeights: true
  modality: ["text"]
scout:
  qualityScore: 25.0
  relevanceScore: 21.2
  whyRelevant: "This item provides insights into real-time applications of LLMs, relevant for understanding deployment and inference efficiency in production environments."
  candidateId: "r4a6a1d649104971"
---

Google DeepMind has launched Magenta RealTime 3, an advanced model for real-time, on-device music audio accompaniment. This model is designed to generate synchronized, responsive musical accompaniment in real-time, steered by live audio input. It features a 2.3B-parameter streaming encoder-decoder model, with a maximum receptive field of 40 seconds of context for past inputs and 20 seconds for past outputs. The model is available for use via Hugging Face, with open weights licensed under Creative Commons Attribution 4.0 International and the codebase under Apache 2.0. According to Google, Magenta RealTime 3 is one of the first open-weights models that can accompany live audio input in real time with low latency control, specifically designed to enable live, interactive musical creation.
