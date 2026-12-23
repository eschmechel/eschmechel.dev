---
name: beepd
tier: featured
order: 5
when: Jan 2026
status:
  - { text: 'Lone Wanderer Award · JourneyHacks 2026', tone: win }
  - { text: 'Solo', tone: muted }
tech: [TypeScript, Hono, Drizzle, D1, Leaflet]
links:
  - { label: repo, href: 'https://github.com/eschmechel/JourneyHacks2026/tree/main' }
  - { label: devpost, href: 'https://devpost.com/software/beepd' }
highlights:
  - Solo-built in 12 hours. 6 Drizzle/D1 tables, with distance and bearing to each person worked out by the Haversine formula
  - Device-secret auth, friend requests, and locations that stop showing after 24 hours
images:
  - { src: '../../assets/projects/beepd-map.webp', alt: '"Everyone Nearby" radar map of Vancouver' }
  - { src: '../../assets/projects/beepd-friends.webp', alt: 'Friends list with request flow' }
verified: false
source: HTN resume (2026-07); rechecked by Claude against JourneyHacks2026 main at f08766d, 2026-12-23
---

A proximity radar for finding friends nearby. A privacy-focused alternative to Snap Map or Find My iPhone.
