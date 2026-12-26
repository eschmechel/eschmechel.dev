---
name: hermes-apprentice
tier: featured
order: 4
when: May 2026
status:
  - { text: 'Winner · Hermes Agent Challenge', tone: win }
  - { text: 'Open source', tone: muted }
tech: [Go, Python, vLLM, ONNX, Prometheus]
links:
  - { label: repo, href: 'https://github.com/eschmechel/hermes-apprentice' }
  - { label: writeup, href: '/blog/skills-are-prompts-heres-how-hermes-apprentice-turns-them-into-weights' }
  - { label: devpost, href: 'https://devpost.com/software/hermes-apprentice' }
highlights:
  - Built a Go proxy that matches requests to known tasks by embedding similarity and routes them to small fine-tuned local models, with a cloud model as the fallback
  - Each new model has to beat the baseline by 10 points on F1 and exact match, then starts on 5% of matching requests
  - Finds the repeated tasks in agent session logs and fine-tunes a Qwen2.5-1.5B for each one
images:
  - { src: '../../assets/projects/hermes-1.webp', alt: 'Apprentice demo script, with the training step simulated' }
verified: false
source: general resume (2026-12-26); checked against hermes-apprentice at d0027c3, 2026-12-26
---

A second learning loop for Hermes Agent: it spots patterns the agent keeps handling, fine-tunes a
small specialist on them, tests it, and routes future matches to a free local endpoint.
