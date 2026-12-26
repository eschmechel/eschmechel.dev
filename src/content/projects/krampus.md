---
name: krampus
tier: featured
order: 1
when: Dec 2026
status:
  - { text: 'Entry · DEV OpenClaw Challenge', tone: accent }
  - { text: 'Synthetic data', tone: muted }
tech: [Go, Python, OpenClaw, NVIDIA OpenShell]
links:
  - { label: repo, href: 'https://github.com/eschmechel/krampus' }
  - { label: demo, href: 'https://www.youtube.com/watch?v=Etkn8QhIv_Y' }
highlights:
  - Each case runs in its own sandbox, limited to one player and a 7-day ban. A permanent ban needs a person's approval
  - Wrote a Go verifier that checks each ban against four separate logs. It rejects all 13 kinds of tampering in its tests
  - Ran a scripted attacker inside the sandbox. Of 16 attempts, only the ban its policy allowed went through
verified: false
source: general resume (2026-12-26); checked against eschmechel/krampus at 2f391b6, 2026-12-26
---

An agent that reviews flagged players for a game server. It reads the evidence, writes a dossier and
applies the sentence.
