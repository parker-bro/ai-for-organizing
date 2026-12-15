# Template: budget page

**One page. No hand-typed totals.** This is the one budget source for the series: close-out's
reconciliation reads it too, never a copy. Every total is computed from rows, and every row ties to a source.
Pick the adapter that fits what you already have.

## Adapters

| Adapter | Use it when | How |
|---|---|---|
| **Sheet template** (default) | You don't have a budget sheet yet | A Google Sheet with the columns below |
| **Map your existing sheet** | You already keep a budget sheet | Fill in the column map below once. Your sheet stays the source; the budget page reads from it. The AI add-on can fill the map for you |
| **Other tool** | Your numbers live in accounting software or a CRM | Export to CSV. Fill in the column map once, and save it with the export, so next time is a re-import |
| **Manual** | Small budget, no sheet | The fill-in table below, with totals computed by the doc or sheet, never typed |

## The sheet template

| Budget line | Program | Year | Planned | Source | Owning role | Actual (optional) |
|---|---|---|---|---|---|---|
| <what the money is for> | <the program it serves> | <year> | <amount> | <grant, earned, donations, reserves> | <one role> | |

Totals by line, program and source are formulas.

## The column map (map-your-sheet and other-tool)

| Kit column | Your column | Notes |
|---|---|---|
| Budget line | | |
| Program | | <if you don't track it, add it> |
| Year | | <or "all one year"> |
| Planned | | |
| Source | | |
| Owning role | | <one role per line; add it if you don't track it> |
| Actual | | optional |

## Floor, plan and stretch

If you picked the scenario format from the [menu](menu.md), add a `Scenario` column (floor · plan ·
stretch) and compute each total from its rows. The session that gathers the budget leaves with the
three figures and a date as its first output, not one number. The frame states all three.

## Reconcile before it leaves

Before the packet goes to anyone outside the room, run the same four people-and-money checks close-out
runs ([`../close-out/reconciliation.md`](../close-out/reconciliation.md)), so the two never disagree:

1. Role ↔ budget line: one owning role per line, every role owns at least one.
2. Role hours vs capacity.
3. Program hours vs role hours.
4. Program dollars vs budget.

Plus: every dollar ties to a source row, and every number has a source and a date. A failed check stays
visible on the page as `⚠ not reconciled`, with which check failed, until the data is fixed or the
facilitator accepts it with a one-line reason.

## Rules

- **Role-level only.** The packet goes to outside readers; no one person's pay or hours (see
  [sensitive topics](../guides/sensitive-topics.md)).
- **The frame's cost line reads from here.**
