# Mode: goals

**What it does:** writes the goals into the goals doc ([`../templates/goals-doc.md`](../templates/goals-doc.md))
in whatever format the profile names, and runs the pass that makes v1.

Every rule reads the framework's slots ([`../frameworks.md`](../frameworks.md)), not its name.

## Small writes (after each wrap)

For each queued write: find the unit it touches or draft it in the framework's shape; write the
change (no source means `baseline: none yet`); note the session and ask it came from. Stage them as
one numbered list; write on "go".

## v1 (after the last working session)

Run in order:

1. **Coverage.** Every series goal that says "produce next year's goals" is served; every candidate key result
   is either a unit, a watched measure, or on the won't-do list with a reason.
2. **Quality test** on every unit; show before and after.
3. **Measurability:** `KR | target | baseline | measurable today? | hole → fix`. A unit that can't be
   measured can't be locked as it stands.
4. **Rank, then apply the limits.** Over the limit goes to `cut_to`, each naming the goal it would
   have served. Show the ranking.
5. **Owners.** One per unit, from the itinerary's deciders.
6. **Won't-do list.** The portfolio cuts happen here, at the end of the series, never mid-series.
7. **Edit pass.**

**Output `plan`:** draft top-down instead, so the goals sit inside the arc: arc → theory of change →
resource envelope → money goal → objectives → key result cuts → budget page → measurability check →
frame last. Steps 1 to 6 above run inside "objectives" and "key result cuts". The packet itself is the
`plan` mode's job ([`plan.md`](plan.md)).

Share v1 at `draft for review` with a comment deadline ([`../templates/v1.md`](../templates/v1.md)).

## The final session

Its agenda is the open comments, nothing else, each through the room test. Housekeeping (format
choices, the next review date, KR definition sign-offs) goes to writing, not minutes. It leaves with
the goals at the last rung the team owns; if an outside audience must bless it, that's `locked for
<audience>`, and `final` comes after their meeting. With output `plan`, it locks the packet too.

Its last output is three to five questions for stakeholders. Draft them before the session from the
decisions the team is least sure of; the room approves them. They open the feedback register.
