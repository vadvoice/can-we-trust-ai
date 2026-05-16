# AI Instructions Demo Repo

This repository is a practical demo of how to configure reusable AI guidance across multiple tools:
- Cursor
- Claude Code
- Gemini CLI

It shows how rules, skills, context files, and architecture/instruction documents can coexist in one project while serving different workflows.

## Routing-first design

All three tool setups in this repo are configured to route by task intent instead of forcing a single default domain:
- **Video requests** -> use `ai-film-script/` guidance.
- **Engineering requests** -> use `ai-website/` guidance.
- **Ambiguous requests** -> ask one short clarifying question.

## What this repo demonstrates

- **Domain instruction packs**
  - `ai-film-script/` for short-form video scenario creation.
  - `ai-website/` for web product and engineering architecture guidance.
- **Cursor persistent rules**
  - `.cursor/rules/` for always-on and scoped behavior.
- **Claude Code memory + skills**
  - `CLAUDE.md` for root project instructions.
  - `.claude/` for [official layout](https://code.claude.com/docs/en/claude-directory): `settings.json`, `rules/`, `skills/`, `commands/`, `agents/`.
  - Optional plugin marketplace: `.claude-plugin/marketplace.json` + `plugins/ai-film-script/`.
- **Gemini CLI project context**
  - `GEMINI.md` with modular `@` imports.
  - `.gemini/context/` and `.gemini/prompts/` for reusable context and prompt templates.

## Repository layout

```txt
.
├── ai-film-script/              # Video scripting instructions and playbooks
├── ai-website/                  # Website architecture and engineering instructions
├── .cursor/rules/               # Cursor rule files (.mdc)
├── .claude/                     # Claude Code project config (skills, rules, agents, commands)
├── .claude-plugin/              # Plugin marketplace manifest
├── plugins/ai-film-script/      # Distributable film-script plugin bundle
├── CLAUDE.md                    # Claude Code root memory
├── GEMINI.md                    # Gemini CLI project context entry
└── .gemini/
    ├── context/                 # Imported context modules
    └── prompts/                 # Prompt templates for demos
```

## Tool setup overview

### Cursor
- Uses `.cursor/rules/*.mdc`.
- Includes always-on and file-scoped rules.
- Useful for enforcing project conventions automatically during agent sessions.

### Claude Code
- Uses root `CLAUDE.md` for default project memory.
- Uses `.claude/` per [Claude directory docs](https://code.claude.com/docs/en/claude-directory).
- Path-scoped rules: `.claude/rules/film-script.md`, `.claude/rules/website-engineering.md`.
- Subagents: `@video-edit-director`, `@script-reviewer` (`.claude/agents/`).
- Film skills (invoke with `/name`):
  - `video-script-15s` — script variants
  - `video-motion-effects` — in-scene motion plan
  - `video-scene-transitions` — transition map between scenes
  - `video-quality-gate` — PASS/FAIL review
- Plugin (optional): `claude --plugin-dir ./plugins/ai-film-script` or install via marketplace; see `.claude/README.md`.

### Gemini CLI
- Uses root `GEMINI.md` for local project context (repo-scoped).
- Imports modular context files via `@./...`.
- Optional commands:
  - `/memory show`
  - `/memory reload`

## Dot vs non-dot folders

- **Hidden config folders (`.claude`, `.cursor`, `.gemini`)** are convention-based locations used by tools for automatic behavior/discovery.
- **Regular folders (`claude`, `cursor`, `gemini`)** are just normal project directories unless explicitly referenced.
- In this repo:
  - `.claude/skills` is auto-discovered by Claude Code.
  - `.cursor/rules` is auto-applied by Cursor.
  - `GEMINI.md` is the entrypoint for Gemini CLI project context, and it imports files from `.gemini/...` by explicit path (folder name alone does not auto-load context).
- If you rename an imported folder, update import paths in `GEMINI.md`.

## Naming note

- The folder name is standardized as `ai-film-script`.
- Keep references consistent across tool configs and skills after future refactors.

## Prompt examples

### 1) Video script generation (15s)

```text
Create 3 Instagram Reels script variants for a new student laptop launch.
Audience: university students
Duration: 15 seconds max
Goal: engagement
Tone: energetic, modern

Return:
1) Hook
2) Timestamped timeline
3) On-screen text
4) Voiceover
5) Edit notes (retime + beat cuts)
6) Audio style + SFX
7) Color/look
8) Single CTA
```

### 2) Script quality review

```text
Review this script for publish readiness.
Check hook strength, pacing, clarity on mute, safety of claims, and CTA quality.
Return PASS/FAIL with critical issues and specific fixes.
```

### 3) Website architecture generation

```text
Design a Turbo monorepo implementation plan for:
- apps/client: Next.js + Tailwind + HeroUI
- apps/api: Deno MVC + Supabase
- packages/shared: Valibot schemas, constants, utilities, business logic

Include security controls, test strategy (Vitest), and Cloudflare deploy flow from main.
```

## Key demo commands

### Claude Code
- `/video-script-15s "Apple student laptop" "college students" "Instagram Reels" "engagement"`
- `/video-motion-effects "hook + 3 scene beats for EV SUV launch" "TikTok" "bold"`
- `/video-scene-transitions film-scripts/your-script.md energetic`
- `/video-quality-gate film-scripts/your-script.md`
- `@video-edit-director` — motion + transitions in one pass
- Plugin dev: `claude --plugin-dir ./plugins/ai-film-script`

### Gemini CLI
- Start in repo root so `GEMINI.md` is auto-loaded.
- `/memory show` to inspect active context.
- `/memory reload` after editing context files.

### Cursor
- Open this workspace in Cursor.
- Start an agent task; project rules in `.cursor/rules` apply automatically.

## Validation checklist after edits

- Cursor: run one video request and one website request; confirm routing behavior.
- Claude: run `/video-script-15s ...` and a website architecture prompt.
- Gemini CLI: run `/memory show` and confirm imports are present, then test one prompt per domain.

## Notes

- Keep root memory files concise (`CLAUDE.md`, `GEMINI.md`).
- Keep long procedures in skills/templates.
- Avoid duplicating the same policy in too many places; prefer one source of truth per tool.

## Official docs

- Claude directory: [https://code.claude.com/docs/en/claude-directory](https://code.claude.com/docs/en/claude-directory)
- Claude skills: [https://code.claude.com/docs/en/skills](https://code.claude.com/docs/en/skills)
- Claude plugins: [https://code.claude.com/docs/en/plugins](https://code.claude.com/docs/en/plugins)
- Reference marketplace patterns: [daymade/claude-code-skills](https://github.com/daymade/claude-code-skills)
- Cursor docs: [https://docs.cursor.com/](https://docs.cursor.com/)
- Gemini CLI docs (`GEMINI.md` context): [https://geminicli.com/docs/cli/gemini-md/](https://geminicli.com/docs/cli/gemini-md/)
