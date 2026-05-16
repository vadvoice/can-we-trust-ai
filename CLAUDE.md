# Claude Code Project Instructions

This repo has two active domains:
- Video scripting: `ai-film-script/`
- Website engineering: `ai-website/`

## Task Routing
- If the request is about scripts, hooks, scenes, retention, or CTA, use `ai-film-script/` and related video skills.
- If the request is about monorepo/client/api/security/testing/deploy, use `ai-website/`.
- If unclear, ask one short clarifying question before producing final output.

## Defaults
- Keep responses concise and actionable.
- Reuse existing repository patterns before introducing new ones.
- For script tasks: one core message, one CTA, hook in first 1-2 seconds.
- For engineering tasks: strict validation, secure defaults, and test coverage for critical paths.

## Claude Code layout
- Project config: `.claude/` ([directory guide](https://code.claude.com/docs/en/claude-directory))
  - `settings.json`, `rules/`, `skills/`, `commands/`, `agents/`
  - See `.claude/README.md` for skill/command list
- Optional plugin: `plugins/ai-film-script/` + `.claude-plugin/marketplace.json`

## Operational Guidance
- Video workflow references:
  - `.claude/skills/video-script-15s/workflow.md`
  - `.claude/skills/video-motion-effects/workflow.md`
  - `.claude/skills/video-scene-transitions/workflow.md`
  - `.claude/skills/video-quality-gate/quality-gate.md`
