---
name: dataforall
tier: featured
order: 6
when: Feb 2026
status:
  - { text: 'Hackathon · HTC 2026', tone: accent }
  - { text: 'Infrastructure lead', tone: muted }
tech: [Python, FastAPI, Docker, Lambda Labs, PostgreSQL, S3]
links:
  - { label: repo, href: 'https://github.com/LMSAIH/htc2026' }
  - { label: devpost, href: 'https://devpost.com/software/data-for-all' }
highlights:
  - Deployed a 4-replica backend and wrote the service that launches H100 GPUs, trying other regions if one is full
  - Added heartbeat checks that fail stalled training jobs and shut down their GPU instances
images:
  - { src: '../../assets/projects/dataforall-hero.webp', alt: 'DataForAll landing page, "AI models that work for people"' }
  - { src: '../../assets/projects/dataforall-missions.webp', alt: 'Missions dashboard with contribution chart' }
verified: false
source: general resume (2026-12-26); checked against LMSAIH/htc2026 at e9e965c, 2026-12-26
---

A platform where people pool and label open datasets, then train models on them with rented GPUs. I led the infrastructure.
