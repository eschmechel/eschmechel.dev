---
name: krampus
tier: featured
order: 8
when: Dec 2026
status:
  - { text: 'Entry · DEV OpenClaw Challenge', tone: accent }
  - { text: 'Synthetic data', tone: muted }
tech: [Go, Python, OpenClaw, NVIDIA OpenShell]
links:
  - { label: repo, href: 'https://github.com/eschmechel/krampus' }
  - { label: demo, href: 'https://www.youtube.com/watch?v=Etkn8QhIv_Y' }
highlights:
  - Each case gets its own sandbox and a policy that allows a kick or a ban of up to 7 days. A permanent ban needs a person's approval
  - krampus-verify checks each sentence against four logs. Its tests tamper with a synthetic run in 13 ways and it rejects each one
verified: false
source: drafted by Claude from eschmechel/krampus at 2f391b6, 2026-12-22
---

An agent that reviews flagged players for a game server's admins. It reads the evidence, writes a
dossier and applies the sentence.
