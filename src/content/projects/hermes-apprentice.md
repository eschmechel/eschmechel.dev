---
name: hermes-apprentice
tier: featured
order: 2
when: May 2026
status:
  - { text: 'Winner · Hermes Agent Challenge', tone: win }
  - { text: 'Open source', tone: muted }
tech: [Go, Python, Unsloth, vLLM, ONNX, Prometheus, Grafana]
links:
  - { label: repo, href: 'https://github.com/eschmechel/hermes-apprentice' }
  - { label: writeup, href: '/blog/skills-are-prompts-heres-how-hermes-apprentice-turns-them-into-weights' }
  - { label: devpost, href: 'https://devpost.com/software/hermes-apprentice' }
highlights:
  - Fine-tunes a Qwen2.5-1.5B specialist (an 18 MB QLoRA adapter) for each task the agent keeps repeating, and serves it locally on vLLM
  - A specialist has to beat the base model by 10 points on a held-out test, then starts on 5% of matching requests. It's pulled if its answers stop agreeing with the bigger model's
  - Finds the repeats in agent session logs with a Go observer, BGE-small ONNX embeddings and cosine-similarity clustering
images:
  - { src: '../../assets/projects/hermes-p95.webp', alt: 'Grafana panel comparing specialist and upstream latency' }
  - { src: '../../assets/projects/hermes-1.webp', alt: 'Apprentice demo script, with the training step simulated' }
  - { src: '../../assets/projects/hermes-2.webp', alt: 'Grafana latency panel by route' }
verified: false
source: HTN resume (2026-07) + dev.to writeup; rechecked by Claude against hermes-apprentice at d0027c3, 2026-12-23
---

A second learning loop for Hermes Agent: it spots patterns the agent keeps handling, fine-tunes a
small specialist on them, tests it, and routes future matches to a free local endpoint.
