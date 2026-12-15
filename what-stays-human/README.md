# What Stays Human

One register for every way your team uses AI, with an owner for each use and the right amount of
review. Review starts high and loosens as a use earns trust. A few steps stay human no matter what.

**You can't steer what you can't see.**

It's built for whoever runs operations for a small team or a team inside a larger company: a
producer, a head of operations, a studio manager. It isn't an AI policy, and it isn't legal advice.
It tells you which uses need a lawyer or a specialist to look, and it keeps the record.

## What it does

| Mode | When you use it | What you get |
|---|---|---|
| **setup** | Once, at the start | Your one-page standard: the four bars, your review levels, your hard lines, who owns what |
| **log** | Someone wants to start using AI for something | One register row, a starting review level, and the steps that stay human |
| **sweep** | Once at the start, then whenever you suspect drift | Proposed rows for everything already in use, with the gaps first |
| **check-in** | Monthly or quarterly | Review levels moved up or down from the record, and a short read-out: what to buy, what guidance to write, who should talk, what leadership can say |

## The idea in three parts

1. **The four bars.** A step stays human if it needs judgment, a relationship, legal standing, or
   voice and strategy. Everything else is a candidate for automation.
2. **The review dial.** Every use gets a level from 3 (specialist review) to 0 (logged). A clean
   record earns one level less at each check-in, down to a floor you set. A problem moves it back
   up at once.
3. **One register.** Every use, its owner role, its data and its review level, in one place. Once
   it's all in one place, it tells you what to buy, what guidance to write, and who should be
   talking to whom.

## Install

1. Download [`what-stays-human.zip`](https://github.com/parker-bro/ai-for-organizing/releases/latest/download/what-stays-human.zip)
   (not GitHub's green "Download ZIP" button, which bundles every kit).
2. In Claude, turn on code execution under Settings → Capabilities, then go to Customize → Skills →
   **+** → Create skill → Upload a skill. In other AI tools, paste `SKILL.md` into a project's
   instructions.
3. Make a Claude Project for it, and say "set up our AI register". It reads anything you link
   first, then asks only what it still needs. Add the `standard.md` it writes to the project's
   files, so every later chat starts from it.

Claude Code or Cowork: `/plugin install what-stays-human --marketplace parker-bro/ai-for-organizing`

**Try it in five minutes, no setup:** paste [`example-register.csv`](example-register.csv) into a
chat with the skill and say "run the AI check-in". It's a made-up production company's register.

The register can live in any sheet, tracker or database. A CSV is fine to start.

## Files

- [`SKILL.md`](SKILL.md): the beliefs, the four bars, the review dial, the four modes and the guardrails
- [`standard-template.md`](standard-template.md): the one-page standard setup fills in for your team
- [`register-template.csv`](register-template.csv): the register's columns, empty
- [`example-register.csv`](example-register.csv): five filled rows for a made-up production company
- [`CHANGELOG.md`](CHANGELOG.md): what changed in each version

Built by Alex Parks from two pieces of his own work: the way a global studio tracked and steered
its generative AI use across every production, and the human-in-the-loop standard he wrote for a
volunteer-run organization.
MIT License.
