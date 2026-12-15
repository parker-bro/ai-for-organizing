# Strategy Series

A kit for running a planning series: several sessions over a few weeks, from the first goals
conversation to goals your leaders lock in the last one, or a full plan built around them. Point it at any unit, from one team to a
whole organization.

**Only bring the room what needs the room.**

It runs by hand, in the tools you already use. Google Docs, Slides and Sheets are the default; there
are notes for [Notion](adapters/notion.md) and for [running it all from one spreadsheet](adapters/sheets-only.md).
Nothing has to be installed. The AI assistant is an optional add-on.

## Start here

1. Read the [quickstart](QUICKSTART.md): your first week, and the three documents that run a series.
2. Read the [room test](room-test.md). It decides what a session spends its minutes on.
3. When you want the whole path, with lead times and roles, read the [runbook](RUNBOOK.md).

To see the whole series on one page, open the [workflow map](map.html). Download the file and open it in a
browser (GitHub shows its code instead). Pick where you're starting, and the steps you'll use light up.

## Words you'll see

| Word | Means |
|---|---|
| Room test | Four questions that decide whether something needs a meeting, one person, or an email |
| Series goal | What the series itself must do, e.g. "produce next year's goals". Not a target |
| Candidate key result | A number someone brings in ("reach 150 members"). It gets tested, not adopted |
| Lock ladder | Who sees the goals next, in order: draft for review, locked for the team, final |
| Rung | One step on the lock ladder. Each session says which rung it reaches |
| Context card | Two lines per topic: why now, and the one fact that matters. Under 40 words |
| Cut line | The topic you stop after if time runs short, named at the start |
| Silent read | The first 10 minutes: everyone reads the cards together, then the end time is confirmed |
| Wrap | The notes after a session: one verdict per question, within 24 hours |
| v1 | The first full draft of the goals, after the last working session |

## Pick your pieces

Use one piece or all of them. The full kit is the agenda, the deck, the overview and the capture grid.
When the goals are locked, two optional steps take them further: [stakeholder input](close-out/stakeholder-input.md) and [close-out](close-out/README.md).

| Piece | What it's for | Works alone? |
|---|---|---|
| [Quickstart](QUICKSTART.md) | Your first week, and the smallest version of the kit | Yes |
| [Runbook](RUNBOOK.md) | The whole series in one doc: phases, roles, lead times | Yes |
| [Room test](room-test.md) | Four questions that keep decisions out of the room when they don't need it | Yes |
| [Itinerary](core/itinerary.md) | The source of truth for the series: goals, decision rights, sessions, inbox | Yes |
| [Session agenda](core/session-agenda.md) | One screen per session, with a context card per topic | Yes |
| [Deck](core/deck.md) | Four slide types, one master each | Yes |
| [Overview visual](core/overview-visual.md) | The big picture the room works from | With an itinerary or agenda |
| [Capture grid](core/capture-grid.md) | Where answers are logged, off-screen | With an agenda |

**Close-out:** [the last step](close-out/README.md): ratified isn't runnable. A Series report,
charters for surviving programs, a live gate, a people-and-money check, and a hand-off.

**Templates:** [goals doc](templates/goals-doc.md) (OKRs and a measurability table) · [pre-read](templates/pre-read.md) ·
[wrap](templates/wrap.md) · [v1](templates/v1.md) · [goals on a page](templates/goals-on-a-page.md) ·
[quarterly check-in](templates/quarterly-check-in.md) · [retro](templates/retro.md)

**Guides:** [facilitator guide](guides/facilitator-guide.md) · [rules for every agenda type](guides/agenda-types.md) ·
[recording and consent](guides/recording-and-consent.md) · [sensitive topics](guides/sensitive-topics.md) ·
[scale knobs](guides/scale-knobs.md)

## Goals or plan

**Goals are year one of a plan.** By default the series ends with the final goals doc. If people
outside the room (advisors, a board, funders) need the why and the where, choose the `plan` output: the
same series, plus a short [plan packet](plan/README.md) around the goals. Four parts: a 2-page strategic
frame, the goals as year one, a 1-page budget and a 1-page situation analysis, each with a
[menu](plan/menu.md) of formats.

**Worked examples:** [Northlight Studio](example/northlight-2027.md), a made-up 12-person studio, with
every template filled in (output `goals`). [Eastside Tool Library](example/eastside-tool-library.md), a
made-up volunteer-run nonprofit, through the whole plan packet (output `plan`).

**Goal formats:** OKRs by default, or goals and KPIs, Rocks, OGSM, V2MOM or your own template. See
[frameworks.md](frameworks.md).

## Add-ons (optional)

| Add-on | What it does |
|---|---|
| [AI assistant](SKILL.md) | Drafts setup, agendas, slide beats, wraps, v1 and the plan packet from the same templates. Proposes; a person approves |
| [Inbox from meeting notes](add-ons/inbox-from-meeting-notes.md) | Catches "take it to the strategy session" punts |
| [Build-return line](add-ons/build-return-line.md) | Tests whether a tool your team builds buys back time |
| [Three hour numbers per role](add-ons/hours-per-role.md) | Separates the hours you work, can afford, and want |

### Installing the AI assistant

1. Download [`strategy-series.zip`](https://github.com/parker-bro/ai-for-organizing/releases/latest/download/strategy-series.zip)
   (not GitHub's green "Download ZIP" button, which bundles every kit).
2. In Claude, turn on code execution under Settings → Capabilities, then go to Customize → Skills →
   **+** → Create skill → Upload a skill. In other AI tools, paste `SKILL.md` into a project's
   instructions.
3. Say "set up our strategy series".

Built by Alex Parks from planning series he has run. MIT License. What changed: [CHANGELOG.md](CHANGELOG.md).
