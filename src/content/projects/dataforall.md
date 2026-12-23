---
name: dataforall
tier: featured
order: 4
when: Feb 2026
status:
  - { text: 'Hackathon · HTC 2026', tone: accent }
  - { text: 'Infrastructure lead', tone: muted }
tech: [Python, FastAPI, Kubernetes, Docker, Lambda Labs, PostgreSQL, S3]
links:
  - { label: repo, href: 'https://github.com/LMSAIH/htc2026' }
  - { label: devpost, href: 'https://devpost.com/software/data-for-all' }
highlights:
  - Ran the FastAPI backend as 4 Kubernetes replicas behind a load balancer, and launched H100s through the Lambda Labs API, trying other regions when one is out of capacity
  - A training job that sends no heartbeat for 5 minutes is marked failed, and the H100 rented for it ($3.29 USD/hr) is shut down
images:
  - { src: '../../assets/projects/dataforall-hero.webp', alt: 'DataForAll landing page, "AI models that work for people"' }
  - { src: '../../assets/projects/dataforall-missions.webp', alt: 'Missions dashboard with contribution chart' }
verified: false
source: HTN resume (2026-07); rechecked by Claude against LMSAIH/htc2026 at e9e965c, 2026-12-23
---

A platform where people pool and label open datasets, then train models on them with rented GPUs. I led the infrastructure.
