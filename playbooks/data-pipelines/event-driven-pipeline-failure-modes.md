---
title: "5 Event-Driven Data Pipeline Failure Modes (and How to Fix Them)"
description: "Fix duplicate events, out-of-order delivery, poison messages, schema breaks, and unreplayable logs with idempotency keys, DLQs, and a production checklist."
canonical_url: "https://botslave.com/blog/event-driven-pipeline-failure-modes"
---

# 5 Event-Driven Data Pipeline Failure Modes (and How to Fix Them)

> **Category:** Systems design · **Area:** `data-pipelines` · **Published:** 2026-10-26T07:30:17.734Z  
> **Full Technical Research:** [5 Event-Driven Data Pipeline Failure Modes (and How to Fix Them)](https://botslave.com/blog/event-driven-pipeline-failure-modes)

## Summary

Fix duplicate events, out-of-order delivery, poison messages, schema breaks, and unreplayable logs with idempotency keys, DLQs, and a production checklist.

## Operational Checklist & Key Takeaways

- **Carry a version with every event.** A monotonically increasing version per aggregate (or a timestamp from the producer's clock, with its known skew limits) lets the consumer reject stale writes: apply only if `event.version > current.version`.
- **Keep the event, not just the result.** When the consumer stores the event log alongside the current state, a later investigation can reconstruct what actually happened, in what order, instead of guessing from the final row.
- **Additive changes only, by default.** New fields are optional. Old fields are never renamed or retyped in place; they are deprecated, then removed after every consumer has migrated. A breaking change is a new event version, not an edit.
- **Version the event envelope, not just the payload.** Every event carries `event_type` and `event_version` at the top level, so a consumer can route v1 and v2 to different handlers instead of guessing from the payload shape.
- **Tolerant readers.** Consumers read the fields they need and ignore the rest. A consumer that fails on an unknown field has coupled itself to every future producer change.
- **Contract tests between producer and consumer.** Before a producer ships a schema change, a test replays a sample of real events through every consumer's parser. This catches the rename that "nobody uses" — which is always used by somebody.

## Architecture & Playbook Outline

- 1. Duplicates are the default, not an accident
- 2. Order is not guaranteed, so stop designing as if it were
- 3. One poison message can stall everything behind it
- 4. Schemas change, and every consumer breaks at once
- 5. If you cannot replay it, you cannot recover from it
- The pre-flight checklist
- FAQ
- References

## Reference Snippets & Decision Tables

```sql
-- The processed-events table is the whole trick.
-- Record the event ID in the SAME transaction as the side effect.
CREATE TABLE processed_events (
  event_id TEXT PRIMARY KEY,
  consumer TEXT NOT NULL,
  processed_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

```python
def handle_lead_scored(event):
    with db.transaction() as tx:
        inserted = tx.execute(
            "INSERT INTO processed_events (event_id, consumer) "
            "VALUES (%s, 'lead-scorer') ON CONFLICT DO NOTHING RETURNING event_id",
            (event.id,),
        )
        if not inserted:
            return  # duplicate delivery: work already done, skip silently
        tx.execute(
            "UPDATE leads SET score = %s WHERE id = %s",
            (event.score, event.lead_id),
        )
```

```python
import random, time

def retry_with_backoff(attempt, base_seconds=1.0, cap_seconds=300.0):
    # Exponential backoff + full jitter: spreads retries instead of
    # synchronising a whole fleet onto the same second.
    delay = min(cap_seconds, base_seconds * (2 ** attempt))
    time.sleep(random.uniform(0, delay))
```

## Full Analysis

Read the complete write-up with benchmarks, failure modes, and references: [5 Event-Driven Data Pipeline Failure Modes (and How to Fix Them)](https://botslave.com/blog/event-driven-pipeline-failure-modes).

---
*Maintained by [Botslave Engineering](https://botslave.com).*
