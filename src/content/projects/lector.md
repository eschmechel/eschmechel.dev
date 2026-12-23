---
name: lector
tier: featured
order: 9
when: Jul to Aug 2026
status:
  - { text: 'Arch + Hyprland', tone: muted }
tech: [Python, ONNX Runtime, Parakeet, Kokoro, Ollama]
links:
  - { label: repo, href: 'https://github.com/eschmechel/lector' }
highlights:
  - Speech recognition and speech output both run locally on the CPU
  - Reopens the microphone when a Bluetooth headset reconnects, because the old stream keeps running and records silence
verified: false
source: drafted by Claude from eschmechel/lector at adc7334, 2026-12-22
---

Dictation and read-aloud for my laptop. Hold a key and speak, and the text is typed at the cursor.
Another key reads highlighted text aloud.
