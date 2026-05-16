# Claude Code configuration

Project-level [`.claude` directory](https://code.claude.com/docs/en/claude-directory) for this repo.

## Layout

| Path | Purpose |
| --- | --- |
| `settings.json` | Project settings (env, permissions when added) |
| `rules/` | Path-scoped guidance (`film-script`, `website-engineering`) |
| `skills/` | Invoked as `/skill-name` or auto-matched by description |
| `commands/` | Same as skills; thin wrappers for discoverability |
| `agents/` | Subagents (`@video-edit-director`, `@script-reviewer`) |

## Film skills

| Skill | Command | Use |
| --- | --- | --- |
| `video-script-15s` | `/video-script-15s` | Draft 15s scripts |
| `video-motion-effects` | `/video-motion-effects` | In-scene motion plan |
| `video-scene-transitions` | `/video-scene-transitions` | Scene boundary transitions |
| `video-quality-gate` | `/video-quality-gate` | PASS/FAIL review |

## Plugin install (optional)

For marketplace/plugin distribution, see `plugins/ai-film-script/` and root `.claude-plugin/marketplace.json`.

```bash
claude --plugin-dir ./plugins/ai-film-script
# Skills appear as /ai-film-script:video-script-15s etc.
```

Local clone: skills in this folder load automatically without the plugin.
