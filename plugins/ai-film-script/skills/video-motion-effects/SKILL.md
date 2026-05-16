---
name: video-motion-effects
description: Plans in-scene motion effects (camera, subject, speed, frame, overlay) for short-form social video. Use when adding motion direction to a script, shot list, or scene timeline, or when the user asks for movement, retime, zoom, or kinetic edit notes.
argument-hint: <script-or-scene-brief> [platform] [energy-level]
---

# Video Motion Effects

Use `ai-film-script` as source of truth, especially:
- `ai-film-script/storytelling/motion-effects.md`
- `ai-film-script/storytelling/scenes.md`
- `ai-film-script/context/stack.md`
- `ai-film-script/context/glossary.md`

## Input
- Brief or script: `$0` (required)
- Platform: `$1` (default: Instagram Reels)
- Energy: `$2` — `subtle` | `medium` | `bold` (default: `medium`)

## Task
1. Parse scenes/timestamps from the input (or propose a 15s scene split if missing).
2. Assign one **primary** motion effect per scene plus optional **accent** (max one stack).
3. Tie each effect to viewer focus and retention (what changes on screen).
4. Note audio/SFX pairing and static-footage fallback.

## Output format
### Motion plan
| Time | Scene | Primary motion | Accent | Intensity | Audio tie-in | Static fallback |
| --- | --- | --- | --- | --- | --- | --- |

### Per-scene notes (bullets)
- Direction for editor/motion designer (camera move, retime %, crop-safe punch-in).
- Do-not-do guardrails (logo crop, double motion, etc.).

### Summary
- Overall motion rhythm (e.g., bold→stable for CTA).
- 2–3 risks and mitigations.

## Constraints
- Hook window (0–2s): at most one bold motion + optional flash accent.
- CTA window: stabilize motion; text must stay readable.
- Max three speed ramps in a 15s piece unless user requests hyper-kinetic style.
- No motion that obscures model identity or regulated claims.

## Supporting files
- [workflow.md](workflow.md) — step-by-step process
- [references/effects-catalog.md](references/effects-catalog.md) — picker catalog
