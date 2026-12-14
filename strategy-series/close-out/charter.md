# Charter: one per surviving program

**Data in the system, prose in the doc.** That's how a charter stays short and never rots.

Charter only programs that survived the cut **and** own a goal. A cut program goes on the won't-do
list, never into a charter.

## The structured half: a row in the `Programs` tab

Lives in the organization's system of record: a sheet tab by default, or a database or tracker.

| Field | Holds |
|---|---|
| Program | Name |
| Purpose | One sentence |
| Owner role | A role, not a person |
| Key results | Each with its metric definition: source, who updates it, how often |
| Budget | A link to its lines in the Budget tab (never retyped) |
| Hours | Committed hours a week, by role |
| Cadence | How often it reviews itself, and where |
| Kill criteria | A result and a review date: "If <result> by <date>, we stop" |
| Gate result | Pass, or the open gaps (from the [live gate](live-gate.md)) |
| Feedback | Links to its register rows |
| Charter doc | Link |

**Kill criteria are the half of the charter everyone skips.** Write them now, while nobody's attached.

## The prose half: the charter doc, one page

```
# <Program> charter
Record: <link to its Programs row>. Owner role: <role>.

## Scope
In: <...>   Out: <...> (see the won't-do list: <link>)

## Decision rights
| Decision | Decides | Consulted | Told |
<3 to 5 rows>

## Escalation trigger
<When this goes up, and to whom: "If <signal>, the owner role raises it with <role> within <days>.">

## Risks
| Risk | Owner role |
<up to 3>

## Sunset path
<If it's killed: what happens to its records, its automations and the promises it made.>

## How the work runs
| Core workflow | Runbook |
```

## Rules

- **The doc copies no structured values.** It links the record once. Key results, budget, hours and
  status live in the row.
- **Unfilled fields read `OPEN`,** never a guess.
- **Name roles, not people,** so it survives a handoff.
