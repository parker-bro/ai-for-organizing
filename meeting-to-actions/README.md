# Meeting → Actions

**Your notetaker writes first. This one checks first.**

An AI skill that turns a meeting transcript into records in the tracker you already use (Airtable,
Asana, Notion, a Google Sheet, or a pasted list). It checks every item against what's already
there, stages one numbered review of new tasks, decisions, open questions, bugs and deliverables,
and writes nothing until a person replies `go`. Each item quotes the line it came from, and
anything it guessed gets a ⚠️. After it writes, it drafts a short "who owes what" note for a
person to send.

It also catches the decision people forget to write down twice: when a meeting changes how
something is done, it proposes the edit to the written rule (a handbook, an SOP, your AI's
standing instructions), so the old rule stops running.

**For** organizers, campaign and coalition staff, and anyone who already has a tracker and is tired
of retyping meeting notes into it, or of finding the same task in it three times.

## Start in three steps

1. **Install.** Download [`meeting-to-actions.zip`](https://github.com/parker-bro/ai-for-organizing/releases/latest/download/meeting-to-actions.zip)
   (not GitHub's green "Download ZIP" button, which bundles every kit and Claude will reject). In
   Claude, turn on code execution under **Settings → Capabilities**, then go to **Customize →
   Skills → + → Create skill → Upload a skill**. Works on the Free plan.
   Claude Code or Cowork: `/plugin install meeting-to-actions --marketplace parker-bro/ai-for-organizing`
2. **Practice (five minutes, no setup).** Paste [`examples/maple-street-standup.md`](examples/maple-street-standup.md)
   into a new chat and say "triage this meeting". It's a made-up meeting with an answer key.
3. **Set it up for real.** Make a Claude Project, say "set up meeting to actions", answer five
   questions, and paste the settings block it prints into the project's instructions. Then say
   "triage my last meeting" (with your meeting tool connected) or paste a transcript.

## What a review looks like

```
📋 Meeting → Actions: Volunteer standup (Oct 14)

✅ Action items → Tasks (3)
  1. Send volunteer FAQ draft — owner: Sam — by Fri Oct 17 (assumed) — ✅ New
     > Sam: "I'll get the FAQ draft out before the weekend."
  2. Book venue for Oct 22 — owner: Ana — ⚠️ Matches "Venue for Show & Tell" (In Progress) → skip?
     > Ana: "Still need a room for the 22nd."
⚡ Decisions (2)
  3a. New volunteers get a buddy call before their first shift — decided by: Ana
📏 Rules a decision changes (1)
  3b. Decision 3a → Volunteer handbook, "Onboarding": "New volunteers can sign up for any open shift."
      → "New volunteers book a buddy call before their first shift." → edit on "go"
🙋 Who owes what by the next meeting
  Sam: 1. Volunteer FAQ draft, by Fri Oct 17 (assumed)

Reply `go` to write all · `skip 2` · `4→decision`
```

## How it's different from your notetaker

Zoom, Fathom and the rest now push action items straight into your tracker. This one reads the
tracker first, so it doesn't add the same task twice; it asks before it writes; and it updates the
rule a decision changes, not just the decision log.

## Before you run it

Tell people the meeting is being transcribed (California and about ten other states require
everyone's consent). Keep voter-file, donor, immigration and health details out of transcripts.
More in [`SKILL.md`](SKILL.md#before-you-run-this).

## Files

- [`SKILL.md`](SKILL.md): the skill itself: beliefs, setup, steps and guardrails
- [`examples/maple-street-standup.md`](examples/maple-street-standup.md): the practice meeting and answer key
- [`CHANGELOG.md`](CHANGELOG.md): what changed in each version

Built by Alex Parks for a volunteer-run political organization. MIT License.
