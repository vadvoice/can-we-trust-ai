---
name: video-quality-gate
description: Reviews social video scripts for retention, clarity, safety, and publish-readiness using a pass/fail checklist. Use before finalizing or exporting a script.
arguments: [script_path]
---

# Video Quality Gate

Use `ai-film-script` quality and safety rules to review the script at `$script_path`.

## Core references
- `ai-film-script/tasks/review/code_review.md`
- `ai-film-script/tasks/review/security_review.md`
- `ai-film-script/tasks/test/unit_tests.md`
- `ai-film-script/tasks/test/edge_cases.md`
- `ai-film-script/checks/checklist.md`
- `ai-film-script/checks/definition_of_done.md`
- `ai-film-script/rules/safety/security.md`
- `ai-film-script/rules/safety/validation.md`

## Review process
1. Read `$script_path`.
2. Evaluate hook strength and first 2 seconds.
3. Evaluate timeline pacing and retention beats.
4. Validate claim safety and consistency.
5. Validate CTA quality and singularity.
6. Report publish decision with actionable fixes.

## Output format
- **Verdict:** PASS or FAIL
- **Critical issues:** bullet list
- **Fix suggestions:** bullet list mapped to issues
- **Optional improvements:** bullet list
- **Final publish checklist:** checked/unchecked items

## Failure conditions
Return FAIL if any of the following is true:
- Hook is not immediate.
- Message is unclear on mute.
- Claims are not verifiable or look risky.
- Multiple CTAs conflict.
- Script lacks clear model/product identity cues.

## Supporting files
- Use [quality-gate.md](quality-gate.md) as the final pass checklist.
