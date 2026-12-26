---
title: "When Agents Outgrow Git: What Anthropic's Scion Migration Teaches Small Automation Teams"
description: "Anthropic replaced Git with Scion at 30,000 merges a day — but Scion is not for you. What actually broke in Git's model, and the ladder of Git-side fixes (partial clone, sparse checkout, worktrees, land queues) that removes the pain without rebuilding version control."
canonical_url: "https://botslave.com/blog/agents-outgrow-git-anthropic-scion-lessons"
---

# When Agents Outgrow Git: What Anthropic's Scion Migration Teaches Small Automation Teams

> **Category:** AI automation · **Area:** `ai-agents` · **Published:** 2026-10-28  
> **Full Technical Research:** [When Agents Outgrow Git: What Anthropic's Scion Migration Teaches Small Automation Teams](https://botslave.com/blog/agents-outgrow-git-anthropic-scion-lessons)

## Summary

Anthropic replaced Git with Scion at 30,000 merges a day — but Scion is not for you. What actually broke in Git's model, and the ladder of Git-side fixes (partial clone, sparse checkout, worktrees, land queues) that removes the pain without rebuilding version control.

## Operational Checklist & Key Takeaways

- Anthropic Engineering, "Redesigning source control at Anthropic" (13 October 2026): https://www.anthropic.com/engineering/redesigning-source-control
- Git documentation, Partial clone and sparse checkout: https://git-scm.com/docs/partial-clone and https://git-scm.com/docs/git-sparse-checkout
- Sapling (open-source scalable version control client): https://sapling-scm.com/
- Jujutsu (open-source version control system with a Git backend): https://jj-vcs.github.io/jj/
- Meta, Mononoke (scalable Git server): https://github.com/facebookincubator/mononoke
- Botslave, "Git for AI Agent Teams: Branching, Review and Provenance When Most Commits Aren't Human": https://botslave.com/blog/git-for-ai-agent-teams

## Architecture & Playbook Outline

- 1. The numbers that forced the move
- 2. What actually broke: three Git assumptions, not Git itself
- 3. What Scion actually is
- 4. The honest translation: what this means at your scale
- 5. The review lesson, restated
- 6. What not to do
- FAQ
- References

## Reference Snippets & Decision Tables

```bash
# Clone history and trees, but fetch file contents on demand.
git clone --filter=blob:none --no-checkout https://example.com/org/repo.git
cd repo
git sparse-checkout set src/ pipelines/
git checkout main
```

```bash
# One isolated checkout per agent task, sharing one object store.
git worktree add ../task-1423 -b task/1423 main
cd ../task-1423
# ... agent works, commits, pushes ...
git worktree remove --force ../task-1423
```

| Symptom you actually see | Cheapest fix that usually works | Escalate when |
|---|---|---|
| CI checkout takes minutes, agents idle waiting | Partial clone + sparse checkout scoped to the job | Checkout still dominates after scoping, or jobs touch the whole tree |
| Agents conflict on the same files daily | One worktree per task, small changesets, rebase just before landing | Conflicts persist with small changesets — the contention is in the code layout, not the tooling |
| Main goes red after agent merges | Land queue: rebase + test on exact tip before landing, replay on move | Queue wait exceeds your delivery target — then the fix is smaller changes, not a faster queue |
| Review queue is the bottleneck, not merges | Semantic review rules: auto-approve comment-only and generated-code churn, human review for logic | Reviewers still read every line — that is a policy problem, not a tooling problem |
| Mirror or cache fleet costs more than the CI it serves | Stop mirroring; sparse checkouts against one canonical remote | Single remote cannot serve peak checkout rate — measure this before assuming it |

## Full Analysis

Read the complete write-up with benchmarks, failure modes, and references: [When Agents Outgrow Git: What Anthropic's Scion Migration Teaches Small Automation Teams](https://botslave.com/blog/agents-outgrow-git-anthropic-scion-lessons).

---
*Maintained by [Botslave Engineering](https://botslave.com).*
