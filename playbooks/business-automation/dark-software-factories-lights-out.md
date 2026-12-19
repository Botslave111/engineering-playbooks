---
title: "Dark Software Factories: What Runs Lights-Out and What Breaks Without a Human in the Loop"
description: "\"Dark factories\" are trending in software: teams where AI agents write, test and ship code with nobody watching. Drawing on real automation work — adversarial scraping pipelines, agent-driven patch rollouts, email validation — this post maps which stages can genuinely run lights-out and where the human checkpoint is load-bearing."
canonical_url: "https://botslave.com/blog/dark-software-factories-lights-out"
---

# Dark Software Factories: What Runs Lights-Out and What Breaks Without a Human in the Loop

> **Category:** Automation · **Area:** `business-automation` · **Published:** 2026-10-23T01:26:36.297Z  
> **Full Technical Research:** [Dark Software Factories: What Runs Lights-Out and What Breaks Without a Human in the Loop](https://botslave.com/blog/dark-software-factories-lights-out)

## Summary

"Dark factories" are trending in software: teams where AI agents write, test and ship code with nobody watching. Drawing on real automation work — adversarial scraping pipelines, agent-driven patch rollouts, email validation — this post maps which stages can genuinely run lights-out and where the human checkpoint is load-bearing.

## Operational Checklist & Key Takeaways

- **Outputs are hard to verify.** A mill measures the part; an agent ships a diff that "passes CI" while subtly changing behavior. Verification in software is usually another program with its own blind spots — not a caliper.
- **The factory floor fights back.** Manufacturing robots do not face an adversary. Scraping, deliverability, fraud detection and security do. An unattended pipeline in an adversarial environment does not degrade gracefully; it degrades silently.
- **Deterministic transforms.** Formatting, linting, code generation from schemas (OpenAPI → clients, protobuf → stubs). The input is a spec; the verifier is a compiler or a diff against the previous generation. This is dark today and has been for years.
- **Dependency-bump proposals.** An agent opens the pull request bumping a library; the gate is the existing test suite plus a policy check on the version range. The agent never merges — the gate decides. Reversible by revert.
- **The human queue is an asset, not a failure.** `queued_for_human` is a designed output. A factory where nobody is ever queued is a factory whose blast radius is capped by luck.
- daily.dev Popular feed — trend signal for this piece (top-10 post on AI-agent "dark software factories", 2026-10-23): https://daily.dev/posts?sortBy=popular

## Architecture & Playbook Outline

- 1. The borrowed term, and what the borrowing gets wrong
- 2. What actually runs lights-out today (and why)
- 3. The failure taxonomy: where lights-out breaks
- 4. The checkpoint design: gates keyed to blast radius
- 5. The lights-out scorecard
- 6. Where the debate should go next
- Frequently asked questions
- References

## Reference Snippets & Decision Tables

```python
from dataclasses import dataclass
from enum import Enum

class BlastRadius(Enum):
    LOW = "low"          # reversible, single-record, retry-safe
    MEDIUM = "medium"    # bulk but reversible within 24h
    HIGH = "high"        # irreversible or customer-facing

@dataclass
class Action:
    name: str
    blast: BlastRadius
    reversible: bool
    undo: callable = None   # must exist if reversible

def gate(action: Action, verifier) -> str:
    """Route an automated action. Returns 'auto', 'auto+watch', or 'human'."""
    # 1. Claim before work: idempotency first — a gate that can't tell
    # "already done" from "do it again" is not a gate, it's a gun.
    if verifier.already_done(action):
        return "skip"

    # 2. Irreversible or high blast radius: a human signs, no exceptions.
    if action.blast == BlastRadius.HIGH or not action.reversible:
        return "human"

    # 3. Medium: run, but watch. Verification is a separate, dumber
    # mechanism than the agent that proposed the action — outcome
    # signals, not "it says it worked".
    if action.blast == BlastRadius.MEDIUM:
        return "auto+watch"

    # 4. Low + reversible + idempotent: genuinely dark.
    return "auto"

def run(action: Action, verifier):
    decision = gate(action, verifier)
    if decision == "skip":
        return {"status": "skipped", "reason": "idempotent claim"}
    if decision == "human":
        return {"status": "queued_for_human", "action": action.name}
    result = action.execute()
    # Auto-rollback on outcome failure, not on self-report.
    if not verifier.outcome_ok(action, result):
        if action.reversible and action.undo:
            action.undo()
        return {"status": "rolled_back", "action": action.name}
    if decision == "auto+watch":
        verifier.register_watch(action, window="24h")
    return {"status": "done", "action": action.name}
```

| Pipeline station | Independent verification cheap? | Reversible? | Adversary present? | Verdict |
|---|---|---|---|---|
| Code formatting / linting | Yes (deterministic) | Yes | No | **Dark** |
| Schema → client generation | Yes (compile + diff) | Yes | No | **Dark** |
| Dependency-bump PRs | Yes (existing test suite) | Yes (revert) | Supply-chain risk at merge | **Dark until merge; human merges** |
| Agent-written feature code | Partially (tests are written by the same mind) | Yes | No | **Auto + human review** |
| Test-plan-free "self-review" by the generating agent | No (same mind judges) | n/a | No | **Not a gate — do not ship on this** |
| Scraping at scale | Only via outcome signals (schema, volume, spot-checks) | Yes | **Yes** (bot detection) | **Dark + drift watch, never dark forever** |
| Email/deliverability pipelines | Only via outcome signals (inbox placement, bounces) | Sends are not | **Yes** (filters, catch-alls lie) | **Human on sends; dark on prep** |
| Canary rollouts with auto-rollback | Yes (health metrics) | Yes | No | **Dark; page a human on rollback** |
| Schema migrations / destructive DB ops | Hard (correctness is the app) | No | No | **Human signs** |
| Bulk customer-facing comms | Hard (tone, accuracy, timing) | No | Reputation risk | **Human signs** |
| Emergency fleet patching | Yes (version probes, health checks) | Mostly | Attackers racing you | **Dark execution, human owns the plan** |

## Full Analysis

Read the complete write-up with benchmarks, failure modes, and references: [Dark Software Factories: What Runs Lights-Out and What Breaks Without a Human in the Loop](https://botslave.com/blog/dark-software-factories-lights-out).

---
*Maintained by [Botslave Engineering](https://botslave.com).*
