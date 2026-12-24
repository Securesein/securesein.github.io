---
title: "NVIDIA Launches Nemotron-Labs Cascade-3: A New 30B MoE Model"
description: "NVIDIA introduces Nemotron-Labs Cascade-3, a 30B Mixture-of-Experts model for agentic coding."
pubDate: 2026-12-24
kind: "release"
format: "news"
topics: ["llms", "agents", "training"]
credit: "scout"
model: "gpt-4o"
source:
  url: "https://huggingface.co/nvidia/Nemotron-Labs-Cascade-3-30B-A3B"
  publisher: "HF org \u2014 NVIDIA (Nemotron)"
release:
  vendor: "nvidia"
  family: "Nemotron-Labs-Cascade"
  version: "3-30B-A3B"
  eventType: "new_model"
  openWeights: false
  modality: ["text"]
scout:
  qualityScore: 25.0
  relevanceScore: 21.2
  whyRelevant: "This model's architecture and open weights provide insights into LLM mechanisms, aiding research in interpretability, security, and efficient inference."
  candidateId: "re0615c63fafda4e"
---

NVIDIA has released Nemotron-Labs Cascade-3, a 30B Mixture-of-Experts (MoE) model designed to deliver advanced agentic coding capabilities. With 3B activated parameters, Cascade-3 is tailored for software engineering, terminal use, front-end coding, cybersecurity, and 3D creation tasks. The model is post-trained from the NVIDIA-Nemotron-3-Nano-30B-A3B-Base-BF16 base model and is available under the OpenMDW License Agreement, version 1.1. You can run Nemotron-Labs Cascade-3 directly from the Hugging Face Hub, making it accessible for local runtimes and cloud-based deployments. According to NVIDIA, Cascade-3 supports a context limit of 1,048,576 tokens, and they claim it offers best-in-class performance for agentic coding tasks. The model's architecture includes 52 layers, comprising 23 Mamba, 23 MoE, and 6 attention layers, with a hidden size of 2,688 and 128 routed experts, of which 6 are selected per token.
