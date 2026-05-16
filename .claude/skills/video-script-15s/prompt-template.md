# Prompt Template

Use this template in Claude Code when generating scripts:

```text
Use `ai-film-script` as source of truth.

Task:
Create [N] short-form script variants for [platform] about [model/product].
Audience: [audience]
Duration: [duration]
Goal: [awareness / engagement / conversion]
Tone: [tone]

Return for each variant:
1) Hook (max 8 words)
2) Timeline with timestamps
3) On-screen text
4) Voiceover
5) Edit notes (retime + beat cuts + transitions)
6) Audio direction (trending style + SFX)
7) Color/look direction
8) One final CTA

Constraints:
- Hook in first 1-2 seconds
- Keep one core message
- Include at least one engagement trigger
- Keep language social-native and concise
```
