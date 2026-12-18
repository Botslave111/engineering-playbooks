---
title: "Git for AI Agent Teams: Branching, Review and Provenance When Most Commits Aren't Human"
description: "AI agents now write code faster than humans can review it, inside a version-control system designed for people. How to adapt branching, review tiers and provenance."
canonical_url: "https://botslave.com/blog/git-for-ai-agent-teams"
---

# Git for AI Agent Teams: Branching, Review and Provenance When Most Commits Aren't Human

> **Category:** AI automation · **Area:** `ai-agents` · **Published:** 2026-10-21  
> **Full Technical Research:** [Git for AI Agent Teams: Branching, Review and Provenance When Most Commits Aren't Human](https://botslave.com/blog/git-for-ai-agent-teams)

## Summary

AI agents now write code faster than humans can review it, inside a version-control system designed for people. How to adapt branching, review tiers and provenance.

## Operational Checklist & Key Takeaways

- **Authors are identifiable and accountable.** A commit has a person behind it who can answer "why?"
- **Commit messages carry intent.** Humans write messages for other humans, however imperfectly.
- **Review bandwidth scales with authors.** If ten people write code, roughly ten people can review it.
- **History is written at human speed.** A busy team produces dozens of commits a day, not hundreds.
- **Branch per task, named for the task**: `agent/<task-slug>`. The branch name is the first piece of provenance.
- **No shared checkouts, ever.** Not between two agents, not between agent and human. Most "agent corrupted my work" stories are shared-working-tree stories.

## Architecture & Playbook Outline

- 1. The assumptions Git makes about you
- 2. What breaks first (and it is not merge conflicts)
- 3. Isolation: one worktree per agent, never a shared checkout
- 4. Commit discipline for machines
- 5. Review is the bottleneck: tier it, gate it, shrink it
- 6. Provenance and the revert-first culture
- 7. A pragmatic workflow, end to end
- 8. Frequently asked questions
- References

## Reference Snippets & Decision Tables

```bash
# Give each task its own workspace + branch
git worktree add ../wt-fix-checkout-timeout -b agent/fix-checkout-timeout
git worktree add ../wt-bump-dependencies   -b agent/bump-dependencies

# List and clean up when tasks finish
git worktree list
git worktree remove ../wt-fix-checkout-timeout
```

```text
Fix checkout timeout by retrying token refresh once

Retry logic added to the payment session client; falls back to
a fresh token on 401 instead of failing the checkout.

Task: checkout-timeout-2026-10-21
Agent: builder-2
Verified: unit tests 42/42, staging smoke check
```

## Full Analysis

Read the complete write-up with benchmarks, failure modes, and references: [Git for AI Agent Teams: Branching, Review and Provenance When Most Commits Aren't Human](https://botslave.com/blog/git-for-ai-agent-teams).

---
*Maintained by [Botslave Engineering](https://botslave.com).*
