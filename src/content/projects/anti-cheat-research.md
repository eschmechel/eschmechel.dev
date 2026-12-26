---
name: anti-cheat-research
tier: featured
order: 2
when: since Oct 2026
status:
  - { text: 'Write-up to come', tone: warn }
tech: [Python, PyTorch, Stable-Baselines3, Modal]
links:
  - { label: repo, href: 'https://github.com/eschmechel/esp-simulator' }
  - { label: paper, href: 'https://arxiv.org/abs/2509.24274' }
highlights:
  - Reran the paper's Gridworld experiment with far less training. Every trend in its main figure went the same way on both seeds, though the absolute numbers differ
  - Extended it so a cheater and a detector train against each other, on 3 seeds across Modal and a home server
verified: false
source: general resume (2026-12-26); checked against NOTES.md and PARTB.md in eschmechel/esp-simulator at a227a94, 2026-12-26
---

Reproducing a published experiment on simulating ESP (wallhack) cheaters, by Park et al., then building on it.
