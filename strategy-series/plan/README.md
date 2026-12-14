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

Add-ons: [governance](governance.md) · [stakeholder input](stakeholder-input.md). The packet also
carries the [feedback register](feedback-register.md) once the stakeholder round starts.

## Gathered during the series

When a session builds its agenda, any topic that produces a plan input is tagged `Feeds plan: <part>`
(for example `Feeds plan: theory of change`). The itinerary keeps one row per part with the session
that gathers it. A part with no session left to gather it is flagged at build time, while there's
still a session to put it in.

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

sessions → v1 (goals, and the packet drafted top-down) → final session → packet finished →
`locked for the stakeholder round` → comments into the feedback register → final goals and final
packet, with a "you said, we changed" page.

**A seam to know about:** the register would normally belong to a close-out step that ends the series.
This kit doesn't have one yet, so the register lives in the packet as a simple table.

## Next year

See [update.md](update.md): year two of the arc becomes year one.
