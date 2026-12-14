# People-and-money reconciliation

**Portfolio-wide, and it blocks completion.** Close-out isn't done while any flag is open. With output
Goals + plan packet, the [budget page](../plan/budget.md) runs these same checks before the packet
leaves, so the two never disagree.

It reads the one budget source (the budget page's adapters: sheet template, your own sheet mapped,
a CSV from another tool, or manual), the `Roles` tab and the `Programs` tab. It never makes a second
budget or owner list.

## The four checks

| Check | Overage | Underage |
|---|---|---|
| Role ↔ budget line | A line owned by two or more roles | A role owning no line, or a line with no owner |
| Role hours vs capacity | Committed hours above what the person has | Target hours above committed |
| Program hours vs role hours | Programs claim more hours than the role has | Role hours no program claims |
| Program dollars vs budget | A program's budget above its lines' total | Budgeted dollars no program claims |

**The rule:** one owning role per budget line, and every role owns at least one line.

## The Roles tab

| Role | Capacity (hours a week) | Committed | Target (optional) |
|---|---|---|---|

Capacity depends on the person in the role, so it's sensitive: the facilitator checks
"committed above capacity" in private notes, and shared outputs show only pass or flag (see
[sensitive topics](../guides/sensitive-topics.md)). The [three hour numbers add-on](../add-ons/hours-per-role.md)
adds Today and the investment case on top of this tab.

## Resolving a flag

A flag is resolved only when:
- **the data is fixed** (the line gets one owner, the hours move), or
- **the facilitator accepts it** with a written one-line reason, kept next to the flag.

Every check also confirms that every number has a source and a date.
