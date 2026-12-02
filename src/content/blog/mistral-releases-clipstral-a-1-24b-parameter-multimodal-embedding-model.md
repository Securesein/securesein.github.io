---
title: "Mistral Releases Clipstral: A 1.24B-Parameter Multimodal Embedding Model"
description: "Mistral has launched Clipstral, a 1.24B-parameter open-weight dual encoder model."
pubDate: 2026-12-02
kind: "release"
format: "news"
topics: ["multimodal", "deep-learning", "evaluation"]
credit: "scout"
model: "gpt-4o"
source:
  url: "https://huggingface.co/mistralai/Mistral-Multimodal-Embed-1B"
  publisher: "HF org \u2014 Mistral"
release:
  vendor: "mistral"
  family: "Mistral-Multimodal-Embed"
  version: "1B"
  eventType: "new_model"
  openWeights: true
  modality: ["text"]
scout:
  qualityScore: 25.0
  relevanceScore: 37.1
  whyRelevant: "This model's multimodal capabilities may provide insights into LLM interpretability and efficiency in reasoning, relevant for understanding internal mechanisms and deployment."
  candidateId: "r40c2ac3f93c1427"
---

Mistral has launched Clipstral, a 1.24B-parameter open-weight dual encoder model designed for embedding images, videos, and multilingual text into a shared 1,024-dimensional space. This model supports text-to-image and text-to-video search, visual search, zero-shot classification, and dataset curation. It features a vision transformer for processing images at their native resolution and aspect ratio, and a lightweight spatio-temporal encoder for video processing. The text tower uses a 131k-entry multilingual tokenizer without a fixed context limit. Clipstral's compact design allows it to index large image and video collections on a single NVIDIA H100. The model is available as a self-contained package on Hugging Face, including weights, tokenizer, image processor, and custom inference code. According to the model card, Clipstral outperforms other models up to 4B parameters in image and video retrieval and ranks second in classification tasks. It maintains consistent performance across resolutions from 224 to 1036 pixels, and excels in multilingual retrieval across 36 languages. The model can be run using Sentence Transformers or Transformers with trust_remote_code=True, supporting both CPU and NVIDIA GPU environments.
