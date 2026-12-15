# Plan output: the goals, wrapped in a plan

**Goals are year one of a plan.** The plan isn't a bigger document. It's the frame that makes the
goals legible to people who weren't in the room.

People say "strategic plan" when they mean "our goals for next year". Their outside readers (advisors,
board members, funders) mean three to five years of why and where. Goals answer one year of what and
how much. The plan output wraps one in the other, using the same series.

## Goals or plan

Setup asks once.

| Output | You leave with | Pick it when |
|---|---|---|
| `goals` (default), shown as **Goals** | The final goals doc | The readers are the people who were in the room |
| `plan`, shown as **Goals + plan packet** | The same goals doc, plus a short packet around it, with the goals as year one | Someone outside the room has to understand, approve or fund it |

`plan` is a superset, not a second process. The sessions are the same. Inputs for the packet are
gathered during the series, not at the end.

## The packet

Four parts, fixed. Each one is a page or two, and each has a [menu](menu.md) of formats to pick from.

| Part | Length | Template |
|---|---|---|
| Strategic frame | 2 pages | [strategic-frame.md](strategic-frame.md) |
| Year one: the goals doc | Linked or embedded, never retyped | [../templates/goals-doc.md](../templates/goals-doc.md) |
| Budget | 1 page | [budget.md](budget.md) |
| Situation analysis | 1-page appendix | [situation.md](situation.md) |

Add-ons: [governance](governance.md) · [stakeholder input](stakeholder-input.md). The feedback
register isn't in the packet: [close-out](../close-out/stakeholder-input.md) owns it, and the final
packet reads from it.

## Gathered during the series

When a session builds its agenda, any topic that produces a plan input is tagged `Feeds plan: <part>`
(for example `Feeds plan: theory of change`). The itinerary keeps one row per part with the session
that gathers it. A part with no session left to gather it is flagged at build time, while there's
still a session to put it in. The default fix is a facilitator drafting step before v1 (the usual
case is the situation analysis); the other two are a writing ask or a pre-read. With a floor, plan and
stretch budget, the money session's first output is the three figures with a date.

## Drafting order

At v1, the facilitator drafts top-down, so the goals sit inside the arc instead of the arc being
written around the goals afterward:

1. Arc
2. Theory of change
3. Resource envelope: roughly how much money and how many hours exist
4. Money goal: what has to be raised or earned
5. Objectives
6. Key result cuts
7. Budget page
8. Measurability check
9. Strategic frame, last

## One end-of-series path

The same path as output Goals, with the packet added: sessions → v1 (goals, and the packet drafted
top-down, shared together for comments) → final session (locks both at `locked for the stakeholder
round`, and approves 3 to 5 stakeholder questions) →
[stakeholder input](../close-out/stakeholder-input.md) (one or more rounds) → final goals doc and final
packet → [close-out](../close-out/README.md) → retro.

The final packet, with its "you said, we did" page read from the register, is the stakeholder outcome
piece. Close-out doesn't make a second one.

## Next year

See [update.md](update.md): year two of the arc becomes year one.
