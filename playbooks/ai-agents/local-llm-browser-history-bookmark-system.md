---
title: "Your Browser History Is a Dataset: Build a Local, Private Bookmark Brain with a Local LLM"
description: "Bookmarks rot and browser history is chronological noise. A local LLM over your own history fixes retrieval without sending anything to the cloud — if you build the pipeline right: a read-only History copy, aggressive filtering, local embeddings, and retrieval that always shows its source link."
canonical_url: "https://botslave.com/blog/local-llm-browser-history-bookmark-system"
---

# Your Browser History Is a Dataset: Build a Local, Private Bookmark Brain with a Local LLM

> **Category:** Browser automation · **Area:** `ai-agents` · **Published:** 2026-10-29  
> **Full Technical Research:** [Your Browser History Is a Dataset: Build a Local, Private Bookmark Brain with a Local LLM](https://botslave.com/blog/local-llm-browser-history-bookmark-system)

## Summary

Bookmarks rot and browser history is chronological noise. A local LLM over your own history fixes retrieval without sending anything to the cloud — if you build the pipeline right: a read-only History copy, aggressive filtering, local embeddings, and retrieval that always shows its source link.

## Operational Checklist & Key Takeaways

- `urls`: one row per distinct URL, with the URL itself, the page title, a visit count, and the last visit time.
- `visits`: one row per visit, with the visit time, the referring visit, and a transition type (typed, link click, reload, and so on).
- SQLite command-line shell documentation: https://sqlite.org/cli.html
- Ollama, local model runtime and embedding API: https://ollama.com/ and https://github.com/ollama/ollama/blob/main/docs/api.md#generate-embeddings
- Botslave, "Arc Is Shutting Down: Build Browser Automation That Survives the Browser": https://botslave.com/blog/arc-shutdown-browser-automation-lessons
- Botslave, "Event-Driven Pipelines Fail in Five Predictable Ways — and How to Design Against Them": https://botslave.com/blog/event-driven-pipeline-failure-modes

## Architecture & Playbook Outline

- 1. Why bookmarks fail, and why history fails differently
- 2. What browser history actually contains
- 3. The pipeline: ingest, clean, enrich, embed, retrieve
- 4. The privacy guardrails most demos skip
- 5. Failure modes that decide whether it survives week two
- 6. The minimal version worth building
- 7. What not to do
- FAQ
- References

## Reference Snippets & Decision Tables

```bash
# Copy first — Chrome locks the live file while it runs.
cp ~/Library/Application\ Support/Google/Chrome/Default/History /tmp/history-copy.db

# Where does your time actually go?
sqlite3 /tmp/history-copy.db \
  "SELECT substr(url, 1, instr(substr(url, 9), '/') + 8) AS domain,
          COUNT(*) AS visits
   FROM urls GROUP BY domain ORDER BY visits DESC LIMIT 15;"
```

| Stage | Input | Output | What breaks if you skip it |
|---|---|---|---|
| Ingest | History copy | New visits, watermarked | Full re-imports, duplicates, a runaway job |
| Clean | Raw visits | Deduplicated, denylisted URLs | Sensitive pages embedded, redirect spam in results |
| Enrich | Clean URLs | Short extracted text or title-only flag | Title-only retrieval oversold as content search |
| Embed | Clean text | Local vectors + model version | Hosted API sees your history; mixed models degrade ranking |
| Retrieve | Query | Ranked links with source labels | Summaries without citations, stale pages on top |

```python
# Denylist: applied at clean time, before any embedding exists.
DENY_PATTERNS = [
    r"bank|payment|checkout",          # financial flows
    r"mail\.|webmail|inbox",           # other people's messages
    r"token=|session=|auth=|otp=",     # credentials in URLs
    r"localhost|127\.0\.0\.1",         # local dev, often sensitive
    r"chrome://|about:",               # browser internals
]

def keep(url: str) -> bool:
    return not any(re.search(p, url) for p in DENY_PATTERNS)
```

## Full Analysis

Read the complete write-up with benchmarks, failure modes, and references: [Your Browser History Is a Dataset: Build a Local, Private Bookmark Brain with a Local LLM](https://botslave.com/blog/local-llm-browser-history-bookmark-system).

---
*Maintained by [Botslave Engineering](https://botslave.com).*
