# Lefthook Workflow

## Hook Management
- Use Lefthook for consistent local quality checks.

## Suggested Hooks
- **pre-commit**
  - `lint`
  - `test:critical`
- **commit-msg**
  - commit message validation (conventional style or team format)

## Rule
No commit should enter `main` flow without passing hook gates locally.
