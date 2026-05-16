# ai-film-script plugin

Claude Code plugin bundling film scripting skills for this repository.

## Install

**Local development (this repo):**

```bash
claude --plugin-dir ./plugins/ai-film-script
```

**From marketplace (after adding repo as marketplace):**

```text
/plugin marketplace add <your-org>/can-we-trust-ai
/plugin install ai-film-script@can-we-trust-ai-film
```

## Skills (namespaced)

| Plugin skill | Purpose |
| --- | --- |
| `/ai-film-script:video-script-15s` | 15s script variants |
| `/ai-film-script:video-motion-effects` | Motion effect plan |
| `/ai-film-script:video-scene-transitions` | Transition map |
| `/ai-film-script:video-quality-gate` | PASS/FAIL review |

## Sync with project `.claude/`

Canonical skill sources for day-to-day work: `.claude/skills/` (short names like `/video-script-15s`).

This plugin directory mirrors those skills for distribution. When editing skills, update `.claude/skills/` then recopy:

```bash
cp -R .claude/skills plugins/ai-film-script/skills
```

## Domain docs

Skills reference `ai-film-script/` in the repo. Install the plugin from this repository root so paths resolve.
