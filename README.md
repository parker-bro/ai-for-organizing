# AI for Organizing Prize submissions

Workflows from a volunteer-run political organization, shared so other organizers can reuse them.

**Start here**
- **The skills** (Meeting → Actions, Intake → Access, What Stays Human, and Strategy Series' optional assistant) install in Claude. Download
  one kit's zip from the [latest release](https://github.com/parker-bro/ai-for-organizing/releases/latest),
  not GitHub's green "Download ZIP" button (that bundles every kit, and Claude will reject it). Then
  follow the install steps in that kit's file. They work on Claude's Free plan.
- **Intake → Access** is a playbook and a skill: read the playbook to map the flow onto your own
  tools, and install the skill to process paper sign-in sheets and find who's stuck.
- **Strategy Series** runs by hand from its templates. Start with its [quickstart](strategy-series/QUICKSTART.md).
- **Using Claude Code or Cowork?** Add this repo as a plugin marketplace instead, and you'll get
  updates when they ship. See [Install as plugins](#install-as-plugins).
- **Each skill works with whatever tracker or docs your AI can reach,** through its connectors, or
  with a list you paste in.

Questions, or want help setting one up? Email [hello@meson.studio](mailto:hello@meson.studio).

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

Built by Alex Parks, 2026.
