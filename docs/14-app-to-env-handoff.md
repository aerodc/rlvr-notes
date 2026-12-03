# App → environment: the handoff, and what it costs

*A week-one observation, offered as a measurement proposal rather than a
recommendation. Nothing here changes anyone's process until it has a number
attached.*

---

## What I observed

Three teams in sequence: an app is cloned, handed to curriculum engineers who write
seed data, prompts and graders, and the result is packaged for a lab.

Each team is good at its step. The cost I want to look at sits **between** the steps.

## The cost we appear to pay twice

To build a clone, someone has to understand what the app does. That understanding
ends up encoded as **code**.

The curriculum engineer then has to recover that understanding — entities, actions,
state transitions, invariants, what is deliberately unsupported — **from the code**.

Code is a lossy encoding of intent. Recovering intent from it is more expensive than
writing it down was. So the same knowledge is purchased twice: once implicitly by
the clone, once explicitly by the person writing tasks against it.

If that is right, it is the largest single line in our unit cost, and it is invisible
because it never appears on anyone's plan.

## The one number

```
unit cost = (clone hours + curriculum hours + validation hours)
            ─────────────────────────────────────────────────
                     usable, calibrated tasks
```

I would like to instrument this for **one app**, end to end, before proposing
anything. Two weeks, one spreadsheet, no process change.

## Three candidate savings

| # | Change | Hypothesis | Cost to try | Risk |
|---|---|---|---|---|
| 1 | **Ship a capability manifest with every clone** | Removes the second understanding pass; the manifest also becomes the skeleton of the grader | ~2 days on one existing app | low — it is an addition to the current deliverable |
| 2 | **Run real open-source software where an equivalent exists** (CRM, ERP, accounting, office suites) instead of rebuilding | Both understanding passes disappear: the software's behaviour *is* the specification | ~1 week on one app | medium — less control over scope; needs a decision on which apps qualify |
| 3 | **Record one expert walkthrough per app** before cloning | Produces the manifest from real behaviour instead of from reading code, and seeds tasks at the same time | ~1 day per app | low — a recorder and one expert for a day |

A manifest is not documentation. It is the machine-readable subset:

```
entities · actions · state transitions · invariants · seed data · known-unsupported
```

The `known-unsupported` field matters as much as the rest. Without it, "done" has no
definition and a two-week clone has no endpoint. A scope contract per app — *these
fifteen workflows, nothing else, stated up front* — is the cheapest way to stop a
clone from expanding to fill the time available.

## What I would need

- **One app, already shipped**, to instrument retrospectively — hours per stage, from
  whoever remembers them.
- **30 minutes each** with the clone lead and the curriculum lead, to check that my
  reading of the handoff is not just the view from outside.
- **One expert for a day**, if candidate 3 looks worth testing.

## What I will not do

- Propose a reorganisation. The teams are correctly shaped for the work they do.
- Change anything in flight.
- Argue from intuition. If the instrumented number does not support it, the proposal
  is dead and I will say so.

---

*The question this is trying to answer: does the handoff cost more than the work on
either side of it? If yes, it is the cheapest thing in the company to fix. If no, I
have learned where the cost actually is, which is worth the two weeks on its own.*
