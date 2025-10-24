# Claude Code RAG

This document summarizes the idea of treating `CLAUDE.md` files as a lightweight RAG (Retrieval-Augmented Generation) system for vibecoding.

---

## Overview
Most teams today use a **single root `CLAUDE.md`** and sometimes subdirectory files. Claude automatically loads these when operating in a repo. However, when projects grow, blindly including all `CLAUDE.md`s can overwhelm context and cause contradictions.

A **RAG-like approach** scopes only the relevant `CLAUDE.md` files into the AI’s context based on the task at hand. This ensures the assistant only sees instructions that matter for the current edit or generation.

---

## Common vs Rare
- **Common**: A root `CLAUDE.md` with project-wide rules; sometimes extra ones in subfolders.  
- **Rare**: A formalized system to dynamically retrieve only the matching `CLAUDE.md`s.  
- **Emerging practice**: Larger teams are beginning to add metadata and loaders to scope context more intelligently.

---

## Retrieval Strategy
1. **Always include root `CLAUDE.md`.**
2. **Include domain-level `CLAUDE.md`** that matches the target path.  
   - Editing `db/models.py` → load `db/CLAUDE.md`.  
3. **Include file-adjacent `CLAUDE.md`** if it exists in the same subdir.  
4. **Exclude irrelevant guidance** (e.g., don’t load frontend rules when editing backend code).

---

## Metadata & Front-Matter
Adding YAML front-matter to each `CLAUDE.md` enables programmatic retrieval:

```yaml
---
scope: ["root","api"]
paths: ["^/api/"]
activity: ["implement","test"]
priority: 80
---
```

This metadata can guide a loader script to decide what to include.

---

## Loader Script Concept
A small script can:
- Discover all `CLAUDE.md` files.  
- Parse front-matter metadata.  
- Match on file path + activity.  
- Assemble context in priority order (root → domain → local).  

This creates deterministic, lightweight retrieval without needing a full vector database.

---

## Benefits
- **Relevance**: AI only sees rules that apply to the current task.  
- **Clarity**: Avoids contradictory instructions from unrelated layers.  
- **Speed**: Keeps context small and focused.  
- **Consistency**: Improves reliability of AI generations across sessions.

---

## Conclusion
While still rare, `CLAUDE.md`-as-RAG is an emerging best practice. It scales AI-assisted coding to larger repos by making guidance retrievable, contextual, and scoped instead of global.
