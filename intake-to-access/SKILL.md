---
name: intake-to-access
description: >-
  Runs the Intake → Access playbook for any flow where people sign up, a person decides, and access
  follows (volunteers, members, a cohort, a roster). Two jobs: Clipboard → records turns a photo of a
  paper sign-in sheet into deduped records staged for approval, and Who's stuck reads your onboarding
  list, shows everyone by stage and days waiting, and drafts the nudges. Writes and sends nothing
  until a person approves. Use when someone says "process this sign-in sheet", "clipboard to
  records", "who's stuck", or "who's waiting in onboarding".
license: CC-BY-4.0
---

# Intake → Access

**Automate everything except judgment.** This skill does the follow-through on signups: it gets
paper signups into your list without duplicates, and it tells you who is stuck and drafts the
message that unsticks them. The three judgments stay human: approve, meet and clear.

The rules it follows are the [playbook](README.md). This file applies them. It is built on three
beliefs:

1. **One person, one record.** A duplicate splits someone's history. When a match is unclear,
   ask a person. Never create a second record to make a problem go away.
2. **Signups don't stall on interest. They stall on follow-up.** Most people who drop out were
   never asked a second time, or were asked by nobody in particular.
3. **Nothing gets written or sent until a person says so.** The AI proposes. A human approves.

---

## Get started

**Install it in Claude** (works on the Free plan):
1. Download [`intake-to-access.zip`](https://github.com/parker-bro/ai-for-organizing/releases/latest/download/intake-to-access.zip).
   Don't use GitHub's green "Download ZIP" button: that bundles every kit, and Claude will reject it.
2. In Claude, open **Settings → Capabilities** and turn on code execution ("Code execution and file
   creation", or "Create and edit files"). Skills need it.
3. Go to **Customize → Skills**, click **+**, then **Create skill → Upload a skill**, and pick the zip.
4. Say "set up intake to access", or skip setup and try the practice sheet below.

**Using Claude Code or Cowork?** Add `parker-bro/ai-for-organizing` as a plugin marketplace and
install `intake-to-access` from it. You get updates when they ship.

**Using another AI tool?** Paste this file and the starter pack into a project's instructions.

**Try it in five minutes, no setup:** [`examples/maple-street-sign-in.md`](examples/maple-street-sign-in.md)
has a made-up sign-in sheet (as a photo and as text), a made-up list and an answer key.

**Works with whatever list your AI can reach.** Connect the sheet, Airtable base or CRM where your
people live, and the skill reads it to catch duplicates and writes the rows you approve. Not
connected? Paste the list in, and copy the approved rows over by hand. No list yet? Start from
[`starter-pack/tracker-template.csv`](starter-pack/tracker-template.csv).

## Before you run this

- **A sign-in sheet is personal data.** Don't post the photo in a group chat or save it to a shared
  drive. Delete it once the rows are in.
- **Keep voter-file data out.** VAN IDs, voting history and party don't go into an AI chat or a
  second tool, even if someone wrote them on the sheet. Your data agreements may forbid it.
- **A checkbox on paper isn't texting consent.** Automated texts need prior written consent under
  the TCPA. Use your intake form to ask for it.
- **Check your AI account's settings** for how your data is stored and whether it's used for
  training, and check whether your organization allows the tool.
- **Nothing is written or sent until a person approves.** That's the design, not a setting.

---

## Configure once

Run "set up intake to access" and the skill asks these questions, or fill them in yourself.

```yaml
people_list: "Airtable | Google Sheet | Action Network | pasted list | ..."
system_of_record: "Where a person's record lives. If it's a CRM (VAN, EveryAction, Action Network),
                   intake matches people there; this list holds onboarding status only."
intake_door: "The one form that creates a person, with its link"   # e.g. your signup form
stages: ["Signed up", "Approved", "Booked", "Met", "Paperwork", "Cleared", "Active"]  # see starter-pack/statuses.md
off_ramps: ["Needs review", "Declined", "Missed it", "Cancelled", "Paused"]
deciders: ["Name A"]            # who approves
hosts: ["Name B", "Name C"]     # who runs the session and clicks "clear"
send_from: "Gmail | Outlook | your email tool | drafts only"
timings:                        # the playbook's defaults; tune to your cycle
  never_booked_nudge_days: 5
  missed_it_reinvite_days: 1
  cancelled_reinvite_days: 7
  stuck_after_days: 14          # anyone in one stage longer than this shows as stuck
```

**No list yet?** Setup offers the starter pack: a tracker with these columns, the status list,
and the six messages. Copy [`starter-pack/`](starter-pack/) into your own tools and edit the
wording to sound like you.

---

## Mode 1: Clipboard → records

Use it after a canvass launch, a house meeting or a tabling shift: "process this sign-in sheet",
with a photo attached.

### 1. Read the sheet
Transcribe every row: name, email, phone, and any interest or skill column. Take the event name and
date from the sheet header, or ask. Mark a cell `❓` instead of guessing a letter, and never invent
an email from a name. If the photo is too blurry to read most rows, say so and ask for another.

### 2. Match every row against your list
- **Exact email** (after trimming spaces and lowercasing) is a match. One match: a known person.
- **Phone** (digits only) is a likely match, never a sure one. Households and offices share phones.
- **Name plus one more signal** (same phone, same street, same email domain) is a likely match.
  A name alone is never a match.
- **Zero or several matches** go to a person. Ambiguity resolves to a human, never to a guess.

### 3. Stage one numbered review

```
Maple Street canvass launch · Sat Dec 5 · 9 rows

✅ New (4)
 1. Rosa Delgado · rosa.d@example.org · (555) 201-4410 · interest: phone banking
 ...
🔁 Already on your list (2)
 5. Tom Becker · stage: Booked (Thu session) · logs this sign-in, changes nothing else
 ...
⚠️ Likely the same person (2)
 7. "J. Okafor" · same phone as Joy Okafor (Paused since Oct) · confirm or treat as new?
 ...
❓ Can't read (1)
 9. Row 9 · name partly legible ("Ma...lla"), email unreadable · fix by hand or skip

Reply "go" to add 1–4 and log 5–6, or name the rows.
```

### 4. On "go", and only then
- **New people:** add them at the first stage, through your intake door if you have one. If your
  form is the only thing allowed to create a person, draft a short personal email to each with
  the form link instead ("We met at Saturday's launch. Here's the two-minute form to get you set
  up."), and send only what the person approves.
- **Known people:** log the sign-in on their record as history. ⛔ Never move a known person
  backwards. An active volunteer who signs a sheet again stays active.
- **Likely matches:** write nothing until a person decides. Then either link the sign-in to the
  existing record or treat it as new.
- **Unreadable rows:** write nothing. List them so someone can fix them from memory.

Confirm what was written, with links, and the rows still waiting on a person.

---

## Mode 2: Who's stuck

Use it weekly, or before a launch: "who's stuck in onboarding?"

### 1. Read the list
Everyone between the first stage and Active. Leave out people parked on purpose (an old imported
list, a paused group) and say how many you left out and why.

### 2. Show everyone by stage and days waiting

```
Who's stuck · Tue Dec 8 · 23 people in onboarding, 5 stuck

Waiting on them (3)
 1. Ana Ruiz · Approved 9 days ago · invite sent Dec 1, never booked, nudge sent Dec 6
    → Next: nothing automatic left. Draft a personal note from Dana?
 2. Kevin Lau · Missed it (Thu session) · re-invite already used Nov 20
    → Next: a person decides. Pause, or a personal call?
 ...
Waiting on a host (1)
 4. Priya Shah · Met Dec 4, not cleared · host: Marcus
    → Next: Marcus clicks clear (or declines). Draft a reminder to Marcus?
Waiting on paperwork (1)
 5. Leo Park · Cleared Dec 2, agreement unsigned
    → Next: the signing-link message, then it waits on Leo.

Everyone else is moving: 18 people, oldest wait 6 days.
```

### 3. Apply the detour rules, don't invent new ones
- **Every detour has exactly one way back** (the playbook's detour table). Suggest that message,
  from [`starter-pack/messages.md`](starter-pack/messages.md), and nothing else.
- **One automatic re-invite, ever.** If someone has already had it, the next step is a person's
  call: a personal note, a pause or a close. Say so instead of drafting another automatic message.
- **If your tools already send nudges** (Mobilize, a form tool, a script), list those as "your
  system sends this next" and don't draft a duplicate.

### 4. Draft, then wait
Draft each message with the person's name and the stage that applies. Group drafts by sender.
Send only what a person approves, and record the date each one went out, so the next run doesn't
repeat it. Never mark a message sent until your email tool confirms it.

---

## Guardrails (each one exists because breaking it once cost someone a record, a booking or a seat)

1. **The click is the judgment.** Never approve, clear, decline or mark attendance for anyone.
   Those are a decider's or a host's clicks.
2. **Never create a person to fix a match.** An unmatched email is usually the same person with a
   new address.
3. **Never move a known person backwards.** A repeat signup is history, not a reset.
4. **One automatic re-invite, ever.** Then a person decides.
5. **Never mark a message sent until the email tool confirms it.**
6. **Freeze before your busiest weeks.** No changes to the setup right before a launch or an
   election.

## Edge cases

- **The sheet has no email column:** match on phone and name, mark every match ⚠️ likely, and
  draft the intake-form message for everyone new.
- **Two sheets from the same event:** merge them first, then match, so one person who signed both
  doesn't show up twice.
- **Handwriting in another language:** transcribe it as written and keep the record in your team's
  language. Mark any guess ❓.
- **Someone asks to be removed:** don't stage them as new. Flag the row for a person to honor the
  request in your system of record.

---

_Built by Alex Parks for a volunteer-run political organization, 2026.
Shared for the AI for Organizing Prize under CC BY 4.0.
Version 1.0 · 2026-12-08 · [What changed](CHANGELOG.md). If your copy is older, download the zip
again and re-upload it._
