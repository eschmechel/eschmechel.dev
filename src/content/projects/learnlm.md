---
name: learnlm
tier: featured
order: 5
when: Jan 2026
status:
  - { text: 'Best Use of SFUCoursesAPI · XHacks 2026', tone: win }
tech: [TypeScript, Hono, Cloudflare Workers, D1, Vectorize, Durable Objects, Deepgram, React]
links:
  - { label: repo, href: 'https://github.com/LMSAIH/xhacks2026' }
  - { label: devpost, href: 'https://devpost.com/software/learn-lm' }
highlights:
  - Built the serverless backend on Cloudflare Workers (66% of the repo's commits), with 11 D1 tables, 3-tier rate limiting and a Vectorize RAG pipeline
  - Built an MCP server exposing 21 tools to VS Code, Cursor and Claude Desktop
  - Voice tutoring over WebSocket Durable Objects, with Whisper, Llama 3.1 8B and Deepgram Aura on Workers AI
images:
  - { src: '../../assets/projects/learnlm-landing.webp', alt: 'LearnLM landing page, "Learn from History''s Greatest Minds"' }
  - { src: '../../assets/projects/learnlm-tutors.webp', alt: 'Choosing a historical tutor for an SFU course' }
  - { src: '../../assets/projects/learnlm-courses.webp', alt: 'Browsing SFU courses' }
verified: false
source: HTN resume (2026-07); rechecked against LMSAIH/xhacks2026 at 97e2124, 2026-12-23
---

An AI tutoring platform for SFU students. My RAG pipeline grounds the tutors in course outlines from SFUCoursesAPI.
