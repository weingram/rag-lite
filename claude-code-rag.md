# Claude Code RAG

This document outlines a detailed approach to treating `CLAUDE.md` files as a lightweight RAG (Retrieval-Augmented Generation) system for vibecoding. Every line below is preserved from the proposed solution.

---

yep — what you’re describing is a tiny, **path-scoped RAG** layer for `CLAUDE.md` (and friends) so the model only sees rules relevant to the task at hand.

Here’s a **practical, minimal RAG blueprint** tuned for vibecoding (no generic RAG fluff):

# Path-Scoped RAG for Vibecoding

## 1) Objectives → what this buys you
- **Relevance:** load only the `CLAUDE.md` that applies to the current edit/generation.
- **Consistency:** avoid conflicting rules (e.g., frontend vs backend).
- **Speed:** small, deterministic prompt assemblies; fewer hallucinations.

## 2) Doc shape (add front-matter to every CLAUDE.md)
Put this at the top of each guidance file to make routing trivial:
```md
---
scope: ["root","api"]               # tags by domain/layer
paths: ["^/api/"]                   # regexes that this file applies to
activity: ["implement","test","migrate","refactor","ui","auth"]
priority: 50                        # 0–100; higher wins ties
expires: "2026-01-01"               # optional: auto-skip after date
---
# CLAUDE.md (API)
...rules...
```

You can keep it in plain YAML front-matter so you don’t need a database.

## 3) Ingestion (simple, file-based)
- Scan repo for `**/CLAUDE.md` (and `Prompting.md`, `Guardrails.md`, `Auth.md`).
- Parse front-matter → build a small **index.json**:
  ```json
  [
    {"file":"./CLAUDE.md","scope":["root"],"paths":["^/"],"activity":["*"],"priority":100},
    {"file":"./api/CLAUDE.md","scope":["api"],"paths":["^/api/"],"activity":["implement","test"],"priority":80}
  ]
  ```
- Optional: chunk long files by headings (≤ 1k tokens) and keep `heading -> chunk` map.

## 4) Retrieval policy (deterministic first, embeddings optional later)
Given `{target_paths, activity}`:
1. Always include `scope: root`.
2. Include any doc whose `paths` regex matches at least one `target_path`.
3. Filter to docs whose `activity` contains the requested activity or `"*"`.
4. Resolve conflicts by `priority` (keep top N KB per band: root, domain, local).
5. **Optional embeddings** (only if you grow): within kept docs, pick the top K chunks semantically similar to `{task + filenames + contracts}`.

## 5) Prompt assembly (stable, small)
Template:
```
[GLOBAL GUARDRAILS]
{{Guardrails.md core rules}}

[PROJECT RULES]
{{root CLAUDE.md trimmed to essentials}}

[DOMAIN RULES]
{{matching domain CLAUDE.md chunks}}

[LOCAL RULES]
{{nearest CLAUDE.md in same subtree}}

[TASK]
You will modify/generate: {{paths}}
Activity: {{implement|test|migrate|refactor|ui}}
Honor contracts and rules above. If a rule conflicts, prefer LOCAL > DOMAIN > PROJECT > GUARDRAILS (unless guardrail is “non-negotiable”).
```

## 6) Selection heuristics (works well in practice)
- **Cap per band:** ~2–4 KB (root), 4–8 KB (domain), 4–8 KB (local).
- **Headings to prefer:** “Commands”, “Do Not Touch”, “Code Style”, “Contracts”, “Module Map”.
- **Auto-fallbacks:** if no domain doc matches, include nearest parent `CLAUDE.md` up the tree.

## 7) Activities & routing examples
- **implement:** prefer “Contracts”, “Code Style”, “Core Files & Utilities”.
- **test:** prefer “Commands (test)”, “Fixtures/Factories”, “Contract examples”.
- **migrate:** prefer DB domain docs + “Do Not Touch” list + “Migration policy”.
- **ui:** prefer frontend domain doc + “State mgmt”, “Styling”, “Accessibility”.

## 8) Governance (keeps it from rotting)
- CI check: every new directory with code must include a `CLAUDE.md` **with front-matter**.
- CI check: front-matter `paths` regex must match at least one file in the PR.
- CI check: `expires` not in the past; warn at 30 days.

## 9) Tiny loader script (drop-in)
This is intentionally small; it reads front-matter, routes by path+activity, prints prompt blocks.

```python
#!/usr/bin/env python3
import re, sys, json, pathlib

ROOT = pathlib.Path(".")
TARGETS = sys.argv[1:-1]              # e.g., paths to edit
ACTIVITY = sys.argv[-1]               # implement|test|migrate|ui|refactor

def parse_front_matter(text):
    if text.startswith("---
"):
        end = text.find("
---", 4)
        if end != -1:
            import yaml
            meta = yaml.safe_load(text[4:end])
            body = text[end+4:].lstrip()
            return meta or {}, body
    return {}, text

def discover():
    items = []
    for p in ROOT.rglob("CLAUDE.md"):
        t = p.read_text(encoding="utf-8", errors="ignore")
        meta, body = parse_front_matter(t)
        meta.setdefault("scope", [])
        meta.setdefault("paths", ["^/"])
        meta.setdefault("activity", ["*"])
        meta.setdefault("priority", 50)
        items.append({"file": str(p), "meta": meta, "body": body})
    return items

def matches(doc):
    act_ok = ("*" in doc["meta"]["activity"]) or (ACTIVITY in doc["meta"]["activity"])
    path_ok = any(
        re.search(rx, "/"+pathlib.Path(t).as_posix().lstrip("/"))
        for rx in doc["meta"]["paths"] for t in TARGETS
    )
    return act_ok and path_ok

docs = discover()
root = [d for d in docs if "root" in d["meta"]["scope"]]
candidates = [d for d in docs if matches(d)]
def top_by_priority(ds, cap):
    return sorted(ds, key=lambda d: d["meta"]["priority"], reverse=True)[:cap]

# assemble
blocks = []
blocks += [("# PROJECT RULES", d) for d in top_by_priority(root, 1)]
blocks += [("# CONTEXT", d) for d in top_by_priority(candidates, 3)]

print("[GLOBAL GUARDRAILS]\n(see Guardrails.md non-negotiables)\n")
for title, d in blocks:
    print(title, d["file"], "\n")
    print(d["body"].strip(), "\n")
print("[TASK]\nModify/Generate:", ", ".join(TARGETS), "\nActivity:", ACTIVITY)
```

Usage:
```
claude-context api/routes/user.py implement | pbcopy
```
Pipe it straight into your assistant.

## 10) Quick QA loop (make it measurable)
- **Hit rate:** % of generations that *don’t* ask for missing rules.
- **Drift rate:** % of PRs violating loaded rules.
- **Token budget:** median assembled context size (<12 KB good).
- **Outcome:** fewer “sorry, I refactored the wrong layer” events.

---

If you want, I can **drop this loader into your `Documents/improving-vibecoding/`** folder as `claude-context.py` (plus a sample front-matter for your existing `CLAUDE.md` files) so you can try the workflow immediately.


## Who uses this?

Right now, what you’re describing — scoping CLAUDE.md files (or any AI guidance files) into context dynamically, almost like lightweight RAG — is still rare and experimental.

Here’s what I can tell you from watching the ecosystem:

⸻

✅ What’s common
	•	Having a single root CLAUDE.md with project-wide rules.
	•	Sometimes sprinkling extra CLAUDE.mds in subfolders.
	•	Anthropic themselves recommend this pattern so Claude automatically picks up the nearest one when operating in a directory.

⚠️ What’s uncommon
	•	A formalized system to selectively load only the right ones into context (like the loader script I outlined).
	•	Using front-matter metadata (scope, paths, activities) to control inclusion.
	•	Treating CLAUDE.md like a RAG knowledge base for coding tasks.

Most people today either:
	1.	Rely on Claude’s built-in recursive directory search, which just slurps multiple CLAUDE.mds and merges them.
	2.	Manually copy/paste relevant snippets into prompts.