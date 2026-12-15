# Free AI kits for organizers

Four kits for the follow-through work that eats an organizer's week. Each one keeps the judgment
calls with a person, and nothing is written or sent until a person approves. Free, and they work on
Claude's Free plan.

## Pick one

| If you need to… | Use | Try it in five minutes |
|---|---|---|
| Turn a meeting into tasks and decisions in your tracker, with no duplicates | [**Meeting → Actions**](meeting-to-actions/) | [Practice meeting](meeting-to-actions/examples/maple-street-standup.md) |
| Get sign-ups into your list and find out who's stuck in onboarding | [**Intake → Access**](intake-to-access/) | [Practice sign-in sheet](intake-to-access/examples/maple-street-sign-in.md) |
| Run a planning series that ends in goals people own | [**Strategy Series**](strategy-series/) | [Quickstart](strategy-series/QUICKSTART.md) (runs by hand; the AI is optional) |
| Keep track of how your team uses AI, and how much review each use gets | [**What Stays Human**](what-stays-human/) | [Example register](what-stays-human/example-register.csv) |

## Install in three steps

1. **Download one kit's zip** from the [latest release](https://github.com/parker-bro/ai-for-organizing/releases/latest).
   Don't use GitHub's green "Download ZIP" button: that bundles every kit, and Claude will reject it.
2. **Upload it in Claude:** turn on code execution under **Settings → Capabilities**, then go to
   **Customize → Skills → + → Create skill → Upload a skill**.
3. **Make it stick:** work inside a Claude Project, run the kit's setup ("set up meeting to actions",
   "set up intake to access", "set up our AI register"), and paste what it prints into the project's
   instructions. Every chat in that project then starts set up.

Each kit works with whatever tracker or docs your AI can reach, through its connectors, or with a
list you paste in. Using another AI tool? Paste the kit's `SKILL.md` into its instructions.

Questions, or want help setting one up? Email [hello@meson.studio](mailto:hello@meson.studio).

## What's in each folder

| Folder | What it is | License |
|---|---|---|
| [`intake-to-access/`](intake-to-access/) | **Intake → Access: Automate Everything Except Judgment.** A tool-agnostic playbook for any flow where people apply, a person decides, and access follows, plus a skill that applies it: a photo of a paper sign-in sheet becomes deduped records staged for approval, and "who's stuck?" shows everyone by stage and days waiting with the nudge drafted. Starter pack included. Volunteer onboarding is the worked example. Formerly `volunteer-onboarding/`. | CC BY 4.0 |
| [`meeting-to-actions/`](meeting-to-actions/) | **Meeting → Actions.** A drop-in AI skill that turns a meeting transcript into tasks, decisions, questions, bugs and deliverables in your existing tracker, with no duplicates and nothing written until a person approves. | MIT |
| [`strategy-series/`](strategy-series/) | **Strategy Series.** A kit for running a planning series by hand: a runbook, the room test, an itinerary, one-screen agendas, four slide masters, an overview and a capture grid, with a fictional worked example. An optional AI skill drafts into the same templates. | MIT |
| [`what-stays-human/`](what-stays-human/) | **What Stays Human.** A drop-in AI skill that keeps one register of every way your team uses AI, gives each use an owner and a review level, and loosens review as a use earns trust. Four bars decide which steps stay human. | MIT |

## Install as plugins

For **Claude Code** and **Cowork** (plugins don't run in Claude chat; use the zips there).

- **Cowork:** open **Customize → Plugins**, choose **Add marketplace**, enter
  `parker-bro/ai-for-organizing`, then install the kits you want.
- **Claude Code:** run `/plugin install intake-to-access --marketplace parker-bro/ai-for-organizing`
  (swap in `meeting-to-actions`, `strategy-series` or `what-stays-human`). On older versions, run
  `/plugin marketplace add parker-bro/ai-for-organizing` first, then
  `/plugin install intake-to-access@ai-for-organizing`.

Updates arrive when a new version is released. Using the zips? Click **Watch → Custom → Releases**
on this repo to hear about new versions, then download and re-upload.

**Visuals**
- [Intake → Access Visuals (volunteer onboarding)](https://docs.google.com/presentation/d/1tL_y3qTbsalg2yBNouJ1_39k1SnZV0V-S_nxgedPSY4/edit)
- [Meeting → Actions Visual](https://docs.google.com/presentation/d/10yx6yWia_UloQsusIIN0KxI6DLqW53ZGnv_sGcLCW-M/edit)

Built by Alex Parks, 2026, from workflows first run at a volunteer-run political organization.
The first two kits won a 2026 AI for Organizing Prize.
