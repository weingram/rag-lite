# Prompting.md

This file defines reusable prompt instructions for vibecoding with AI models.

## General Principles
- Always read the nearest `Claude.md` before generating or editing code.
- Always declare contracts (inputs, outputs, side effects) before implementing functions.
- Always generate unit tests alongside new code.
- When in doubt, ask AI to produce a step-by-step plan first, then code.

## Reusable Prompt Patterns

### Implementing a New Function
```
Read the relevant Claude.md. Based on the documented contracts, create a function
skeleton with contract comments, then fill in implementation. Generate unit tests
for this function and ensure they pass.
```

### Extending an Existing Module
```
Read this module's Claude.md and existing contract comments. Extend the module by
adding the requested functionality. Do not break existing contracts. Update tests
and Claude.md if assumptions change.
```

### Writing Tests First
```
Based on the function contract, generate unit tests first. Then generate code to
make those tests pass.
```
