# Mode: goals

**What it does:** writes the plan into the goals doc ([`../templates/goals-doc.md`](../templates/goals-doc.md))
in whatever format the profile names, and runs the pass that makes plan v1.

Every rule reads the framework's slots ([`../frameworks.md`](../frameworks.md)), not its name.

## Small writes (after each wrap)

For each queued write: find the unit it touches or draft it in the framework's shape; write the
change (no source means `baseline: none yet`); note the session and ask it came from. Stage them as
one numbered list; write on "go".

## Plan v1 (after the last working session)

Run in order:

1. **Coverage.** Every series goal that says "produce a plan" is served; every candidate key result
   is either a unit, a watched measure, or on the not-doing list with a reason.
2. **Quality test** on every unit; show before and after.
3. **Measurability:** `KR | target | baseline | measurable today? | hole → fix`. A unit that can't be
   measured can't be locked as it stands.
4. **Rank, then apply the limits.** Over the limit goes to `cut_to`, each naming the goal it would
   have served. Show the ranking.
5. **Owners.** One per unit, from the itinerary's deciders.
6. **Not-doing list.** The portfolio cuts happen here, at the end of the series, never mid-series.
7. **Edit pass.**

Share v1 at `draft for review` with a comment deadline ([`../templates/plan-v1.md`](../templates/plan-v1.md)).

## The final session

Its agenda is the open comments, nothing else, each through the room test. It leaves with the plan at
the last rung the team owns; if an outside audience must bless it, that's `locked for <audience>`, and
`final` comes after their meeting.
