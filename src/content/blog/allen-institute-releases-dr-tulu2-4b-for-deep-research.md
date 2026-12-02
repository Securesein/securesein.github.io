---
title: "Allen Institute Releases DR-Tulu2-4B for Deep Research"
description: "Allen Institute for AI introduces DR-Tulu2-4B, a 4B-parameter model for advanced question-answering and research tasks."
pubDate: 2026-12-02
kind: "release"
format: "news"
topics: ["llms", "agents", "reinforcement-learning"]
credit: "scout"
model: "gpt-4o"
source:
  url: "https://huggingface.co/allenai/DR-Tulu2-4B"
  publisher: "HF org \u2014 Ai2"
release:
  vendor: "ai2"
  family: "DR-Tulu"
  version: "2-4B"
  eventType: "new_model"
  openWeights: true
  modality: ["text"]
scout:
  qualityScore: 25.0
  relevanceScore: 21.2
  whyRelevant: "This model provides insights into LLM architecture and performance, relevant for understanding mechanistic interpretability and deploying models effectively in production."
  candidateId: "r78e96bea920a7e6"
---

The Allen Institute for AI (Ai2) has released DR-Tulu2-4B, a dense 4 billion parameter model designed for Deep Research, built on the Qwen3.5-4B framework. This model is tailored for iterative question-answering, document reading, and reasoning across multiple turns, boasting a 128K-token context window and supporting up to 150 tool calls per rollout. Licensed under Apache 2.0, it is available for research and educational purposes, with open weights accessible via GitHub. DR-Tulu2-4B can be deployed locally or through APIs, allowing users to create customized search environments for continued training. Ai2 claims that DR-Tulu2-4B achieves state-of-the-art results on 9 out of 10 benchmarks among open Deep Research agents, coming within 0.9 points of a model approximately 100 times its size. The model's performance is particularly notable on benchmarks like BrowseComp and GAIA, where it excels in synthesizing information and generating comprehensive reports.
