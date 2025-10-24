# Vibecoding Guidelines

This repository contains practical, actionable guidelines for improving the execution of AI-assisted coding ("vibecoding").

---

## 1. Documentation Guidelines
- Place a `Claude.md` in each subdirectory (`api/`, `db/`, `services/`, etc.).
- Keep `Claude.md` short (100–200 lines max).
- Include purpose, contracts/interfaces, assumptions, shortcuts, known risks.
- See [CLAUDE_EXAMPLE.md](CLAUDE_EXAMPLE.md) for a full template.

---

## 2. Comments & Contracts
- All public functions/classes must declare input assumptions, output guarantees, and side effects in comments.
- Add file-level purpose comments at the top of each file.
- Use prompt anchors in code: `# Prompt: see Claude.md(api) section "Auth Flow"`.

---

## 3. Experimental Code Handling
- Mark provisional AI-generated code with `# EXPERIMENT(vibe-YYYY-MM-DD)`.
- Experiments must be cleaned up or promoted within 2 weeks.
- CI should fail if expired experiments remain.

---

## 4. CI / Workflow Guardrails
- Fail build if `Claude.md` missing in changed directories.
- Fail if contract comments absent on public symbols.
- Enforce experiment expiry policy.
- Run fast contract/unit tests (<2 min) on each PR.

---

## 5. Contracts & Interfaces
- Define interfaces first (Pydantic models, OpenAPI stubs, proto files).
- AI should fill in logic only after contracts are defined.
- Version models and APIs (`UserV1`, `UserV2`) to allow evolution.

---

## 6. Testing Practices
- Generate unit tests alongside code during vibecoding.
- Tests must align with declared contracts.
- Use integration tests at PR merge to validate interoperability.

---

## 7. Architecture & Guardrails
- Top-level `Architecture.md` should define domains, layers, and allowed dependencies.
- Maintain `Guardrails.md` listing non-negotiable rules (async I/O, no direct DB in API, etc.).
- Maintain `Auth.md` describing authorization enforcement and rules.

---

## 8. Prompting Practices
- Maintain `Prompting.md` with reusable instructions for AI codegen.
- Always reference local `Claude.md` before writing code.
- Always declare contracts before implementations.

---

## 9. Front-End Guidelines
- Define component structure, state management, styling system, and API access rules.
- Provide AI with explicit mandates to avoid mixed coding styles.

---

## 10. Recursive Codegen Workflow
- Break generation into passes:
  1. Contracts/interfaces
  2. Unit tests
  3. Implementation
  4. Run/refine until green
- For large systems, generate directory/file layout → Claude.md skeletons → contracts → implementations.

---

## Example Files
- [CLAUDE_EXAMPLE.md](CLAUDE_EXAMPLE.md): Example `Claude.md` template with structured sections.
