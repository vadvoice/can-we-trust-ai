---
name: video-scene-transitions
description: Designs scene-to-scene transitions (cuts, match moves, whips, ramps) beat-synced for short-form video. Use when mapping transitions between scenes, fixing pacing, or adding transition + SFX direction to a script or edit plan.
argument-hint: <script-or-scene-list> [style-preset]
---

# Video Scene Transitions

Use `ai-film-script` as source of truth, especially:
- `ai-film-script/storytelling/scene-transitions.md`
- `ai-film-script/storytelling/scenes.md`
- `ai-film-script/storytelling/motion-effects.md`
- `ai-film-script/context/glossary.md`

## Input
- Scenes or script: `$0` (required)
- Style preset: `$1` — `energetic` | `premium` | `ugc` (default: `energetic`)

## Task
1. List scene boundaries with timestamps.
2. For each `A → B` boundary, choose a transition type and duration.
3. Specify SFX and the **new information** revealed in the first frame of B.
4. Flag boundaries that should stay hard-cut for clarity or compliance.

## Output format
### Transition map
| Boundary | Time | Out (A) | Transition | Duration | SFX | In (B) | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- |

### Beat sync notes
- BPM or "perceived beat" guidance if music is unknown.
- Frames to nudge if VO phrase must not be split.

### Risk register
- Transitions that may fail on mute or on low-end devices.
- Suggested safer alternates.

## Constraints
- Default to hard cut unless story or style preset justifies flair.
- No more than two non-hard transitions in the first 5 seconds (15s format).
- CTA scene: prefer hard cut or soft dissolve; no whip into small text.
- Match brand safety: no strobing flash chains.

## Supporting files
- [workflow.md](workflow.md)
- [references/transition-catalog.md](references/transition-catalog.md)
