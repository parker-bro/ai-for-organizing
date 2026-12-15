# Mode: plan

**What it does:** when the output is `plan`, assembles the packet around the goals
([`../plan/README.md`](../plan/README.md)). It runs with v1, so the final session can lock
both. It isn't a second process: inputs were tagged
`Feeds plan: <part>` during the series, and v1 was drafted top-down in goals mode.

## Step 1: Gather

Read the itinerary's plan-inputs rows and the format picked per part ([`../plan/menu.md`](../plan/menu.md)),
every wrap item tagged `Feeds plan`, the goals doc, and the budget source (the sheet, the mapped sheet,
or the CSV and its saved column map).

Check each part against what it needed from the series:

| Part | Gathered by | Must arrive as |
|---|---|---|
| Situation analysis | Facilitator drafting step (default), or a pre-read | 1 page, every fact dated |
| Theory of change, arc | Their tagged sessions | The room's words, from the wraps |
| Budget | The session tagged `Feeds plan: budget` | One page; with the scenario format, floor / plan / stretch figures and a date |
| Add-ons | Their tagged sessions, if picked | As the menu format says |

A part with no input yet: draft it now as a facilitator step and mark it `draft, not discussed`.

## Step 2: Draft each part

1. **Situation analysis** (1 page) in the picked format, every fact dated.
2. **Budget** (1 page) from the adapter. Never type a total. For map-your-sheet or other-tool, propose
   the column map from the sheet's headers and ask the person to confirm it once; save it.
3. **Reconcile** the budget with close-out's four people-and-money checks
   ([`../close-out/reconciliation.md`](../close-out/reconciliation.md)), plus every dollar to a source
   row and every number sourced and dated. Anything that fails shows `⚠ not reconciled`.
4. **Year one:** link or embed the goals doc. Never retype it.
5. **Add-ons** if picked: governance, stakeholder input.
6. **Strategic frame** (2 pages), last. Priorities copied word for word from the goals doc; cost read
   from the budget page.

## Step 3: Stage it, then stop

Run it alongside v1, not after the final session. Show the packet as one numbered review, with any
`⚠ not reconciled` lines first. On "go", write it at `draft for review` and share it with v1 for
comments. The final session locks it with the goals doc at `locked for the stakeholder round`.

## After the stakeholder round

Close-out owns the register ([`close-out.md`](close-out.md)). Once stakeholder input is closed, apply the
incorporated and partly points to the goals doc and packet, and draft the packet's "you said, we did"
page from the register's dispositions. That final packet is the stakeholder outcome piece.
