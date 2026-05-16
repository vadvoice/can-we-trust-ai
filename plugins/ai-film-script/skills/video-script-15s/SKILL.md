---
name: video-script-15s
description: Generates short-form 15-second social video scripts with hook-first pacing, scene timing, edit notes, and single CTA. Use when creating Instagram Reels, TikTok, or YouTube Shorts scripts.
arguments: [product, audience, platform, goal]
---

# Video Script 15s

Use `ai-film-script` as source of truth.

## Core references
- `ai-film-script/context/architecture.md`
- `ai-film-script/context/domain.md`
- `ai-film-script/rules/coding/style.md`
- `ai-film-script/rules/coding/functions.md`
- `ai-film-script/storytelling/scenes.md`
- `ai-film-script/storytelling/motion-effects.md`
- `ai-film-script/storytelling/scene-transitions.md`
- `ai-film-script/examples/patterns.md`
- `ai-film-script/examples/anti_patterns.md`

## Task
Create 3 script variants for:
- Product: `$product`
- Audience: `$audience`
- Platform: `$platform`
- Goal: `$goal`

## Output format per variant
1. Hook (max 8 words)
2. Timeline from 0:00 to 0:15 with scene-by-scene actions
3. On-screen text for each scene
4. Voiceover lines (short, natural)
5. Edit notes (retime points, beat cuts, transitions)
6. Audio direction (trending style + SFX accents)
7. Color/look direction tied to product identity
8. Final CTA (single action only)

## Constraints
- Hook appears in first 1-2 seconds.
- First clear product reveal by second 3.
- Keep one core message per variant.
- Add retention beats every 2-4 seconds.
- Avoid generic intros and multi-CTA endings.

## Follow-up skills
After the user picks a variant, offer:
- `/video-motion-effects` — per-scene motion plan
- `/video-scene-transitions` — boundary transition map
- `/video-quality-gate` — publish review

## Supporting files
- Use [workflow.md](workflow.md) for generation flow.
- Use [prompt-template.md](prompt-template.md) for reusable prompt format.
