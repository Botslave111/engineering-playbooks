---
title: "Which Task to Automate First: An Intake Triage Scorecard"
description: "Triage automation candidates on frequency, rule stability, exception rate, data access, ownership and reversibility before you commit to a first workflow."
canonical_url: "https://botslave.com/blog/which-task-to-automate-first"
---

# Which Task to Automate First: An Intake Triage Scorecard

> **Category:** Automation · **Area:** `business-automation` · **Published:** 2026-11-26T07:39:45.782Z  
> **Full Technical Research:** [Which Task to Automate First: An Intake Triage Scorecard](https://botslave.com/blog/which-task-to-automate-first)

## Summary

Triage automation candidates on frequency, rule stability, exception rate, data access, ownership and reversibility before you commit to a first workflow.

## Operational Checklist & Key Takeaways

- [ ] One paragraph defines a completed item, with one complete and one incomplete example.
- [ ] A redacted sample set covers a normal case, an edge case and a failure case.
- [ ] A named business owner and a named reviewer exist, with review capacity stated.
- [ ] The exception route says who decides, what they see and how the decision is recorded.
- [ ] The risk tier and approval boundary are written down; if the action affects customers, money or sensitive information, approval stays with a person.
- [ ] A stop rule names the conditions for pausing or abandoning the pilot and who can call it.

## Architecture & Playbook Outline

- The first automation is a selection problem
- What the public playbooks get right
- Inputs: the evidence an intake needs
- The Automation Intake Scorecard
- Outputs and decision rights
- Worked example: three candidates, one first pilot
- Failure handling and tradeoffs
- Acceptance checks before you commit
- What this method does not settle
- Sources
- Scope the first workflow with evidence
- Related research

## Reference Snippets & Decision Tables

| Input | Why it matters | What useful evidence looks like |
|---|---|---|
| Task and trigger | Defines the boundary of the first build | A named event, schedule or handoff that starts the work, not "whenever it comes up" |
| Frequency and item count | Shows whether the work is repetitive at a useful scale | A count from the team's own records for a stated period, with the source of the count |
| Systems and access method | Exposes dependencies before a quote | The applications involved and whether the task uses an export, an API, a portal or a person's login, described without credentials |
| Input examples | Reveals variation that a demo hides | One normal case, one edge case and one failure case, redacted |
| Decision rule | Separates rule-based work from judgment | A written rule, or an explicit note that the decision depends on judgment and who holds it |
| Exception sample and current handling | Makes the hidden workload visible | Recent cases that needed a person, what that person decided and where the decision was recorded |
| Output and definition of done | Prevents "it ran" from being mistaken for "it worked" | One paragraph plus an example of a complete item and an incomplete item |
| Owner and reviewer | Establishes accountability and review capacity | Named roles for the business owner and the person who reviews exceptions, not just a team name |
| Risk tier and reversibility | Sets the approval boundary | Whether the action touches customers, money or sensitive information, and whether a wrong action can be undone |
| Fallback and constraints | Defines what happens when the automation is unavailable | The current manual path, timing constraints, access limits and any data-handling requirements |

| Dimension | The question | 0 | 1 | 2 | 3 | Evidence to attach |
|---|---|---|---|---|---|---|
| Frequency and repetition | How often does the task run, and how predictable are the items? | Rare or ad hoc | Monthly or irregular | Weekly or several times a week | Daily or many times a day, with predictable items | Count for a stated period; items per run |
| Rule stability | Could a new team member apply the decision rule from a written description? | Tacit or contested | Written but changing often | Written, with occasional change | Stable written rule a new person can apply | The rule itself; date last changed |
| Exception rate and containment | What share of cases need judgment, and where do they go? | Most cases need judgment, with no route | Frequent exceptions, handled ad hoc | A minority, with a named reviewer | Rare, known exceptions with a defined route | A labelled sample of past cases; normal, edge and failure counts |
| Data access and input standardisation | Are the inputs structured, and is access documented and permitted? | Access unclear, inputs unstructured | Possible but unstable | Documented access, mostly standard inputs | Documented access, structured inputs, stable schema | Sample inputs; an access note without credentials |
| Ownership and review capacity | Is there a named owner, and is there time to review exceptions? | No owner or reviewer time | An informal owner | A named owner, with review load estimated | Owner and reviewer capacity agreed | Names and roles; review estimate and source |
| Reversibility and risk | If the automation writes, what is the worst credible outcome, and can it be undone? | Irreversible action involving money, customers or sensitive information, with no gate | Customer-visible, or reversible only with manual cleanup | Internal write with pre-write capture and approval | Read-only or draft output | Risk tier; approval boundary; rollback note |

| Dimension | A: weekly report | B: enquiry triage | C: supplier price update |
|---|---:|---:|---:|
| Frequency and repetition | 2 | 3 | 1 |
| Rule stability | 3 | 1 | 2 |
| Exception rate and containment | 2 | 1 | 2 |
| Data access and input standardisation | 3 | 2 | 1 |
| Ownership and review capacity | 2 | 2 | 1 |
| Reversibility and risk | 3 | 1 | 2 |
| **Total** | **15** | **10** | **9** |

## Full Analysis

Read the complete write-up with benchmarks, failure modes, and references: [Which Task to Automate First: An Intake Triage Scorecard](https://botslave.com/blog/which-task-to-automate-first).

---
*Maintained by [Botslave Engineering](https://botslave.com).*
