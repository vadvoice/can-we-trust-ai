# GEMINI Project Context

Use this repository as the source of truth.

## Active domains
- `ai-film-script`: short-form video scenario generation and review.
- `ai-website`: technical architecture and engineering rules.

## Task routing
- For script/hook/scene/retention/CTA requests, prioritize film-script context.
- For monorepo/client/api/security/testing/deploy requests, prioritize website context.
- If intent is ambiguous, ask one concise clarifying question.

## Context modules
@./.gemini/context/film-script-core.md
@./.gemini/context/film-script-output-format.md
@./.gemini/context/website-core.md

## Global operating rules
- Prefer concise, actionable responses.
- Reuse existing repository conventions before introducing new patterns.
- For script tasks, keep one core message and one CTA.
- For engineering tasks, prioritize validation, security, and critical tests.
