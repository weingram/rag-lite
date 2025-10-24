# Guardrails.md

This file defines non-negotiable rules for AI-generated code.

## General Coding Rules
- All I/O must be async (never block).
- No direct DB queries from API layer — only via repository/service layer.
- All API calls must go through generated clients, not ad-hoc fetches/requests.
- Public functions must include contract comments.

## Experiments
- All provisional code must be tagged with `# EXPERIMENT(vibe-YYYY-MM-DD)`.
- Experiments must be cleaned up or promoted within 2 weeks.
- CI will fail if expired experiments remain.

## Testing
- Every new function must include at least one test.
- Integration tests are mandatory for PR merges.

## Style
- Type annotations required everywhere (functions, variables).
- Follow project-wide linting rules (ruff, mypy, etc.).
