---
paths:
  - "ai-film-script/**"
  - ".claude/skills/video-*/**"
---

# Film Script Rules

- Source of truth: `ai-film-script/` (context, storytelling, checks, playbooks).
- One core message and one CTA per script variant.
- Hook in first 1–2 seconds; product identity visible by ~3s.
- Use skills for workflows:
  - `/video-script-15s` — draft scripts
  - `/video-motion-effects` — in-scene motion plan
  - `/video-scene-transitions` — boundary transition map
  - `/video-quality-gate` — publish readiness
- Motion and transitions: see `ai-film-script/storytelling/motion-effects.md` and `scene-transitions.md`.
- Do not duplicate long policy in outputs; link to domain files when needed.
