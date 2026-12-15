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
5. **Make it stick.** Run it inside a Claude Project, and paste the settings block that setup prints
   into the project's instructions. Every chat in that project then starts set up. Outside a
   project, each new chat forgets your answers.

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

Run "set up intake to access" and the skill asks these questions, or fill them in yourself. When
setup is done, print the filled-in block and tell the person to paste it into their Claude
Project's instructions (or their AI tool's standing instructions), so the next chat starts set up.

```yaml
people_list: "Airtable | Google Sheet | Action Network | pasted list | ..."
system_of_record: "Where a person's record lives. If it's a CRM (VAN, EveryAction, Action Network),
                   intake matches people there; this list holds onboarding status only."
intake_door: "The one form that creates a person, with its link"   # e.g. your signup form
stages: ["Signed up", "Approved", "Booked", "Met", "Paperwork", "Cleared", "Active"]  # see starter-pack/statuses.md
off_ramps: ["Needs review", "Declined", "Missed it", "Cancelled", "Paused"]
parked_stage: "Dormant: not onboarded"   # final stage for people who never finished; see Returning people
keep_first_value: ["joined_on", "first_referral"]   # never overwritten by a repeat signup
old_evidence_counts: null       # does paperwork signed in an old system count for a returner?
                                # set true or false, and note who decided and when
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

A match to someone at the parked stage shows under 🔁 as "Dormant: not onboarded · restarts at
Signed up", so the reviewer sees the restart before saying go.

### 4. On "go", and only then
- **New people:** add them at the first stage, through your intake door if you have one. If your
  form is the only thing allowed to create a person, draft a short personal email to each with
  the form link instead ("We met at Saturday's launch. Here's the two-minute form to get you set
  up."), and send only what the person approves.
- **Known people:** log the sign-in on their record as history. ⛔ Never move a known person
  backwards. An active volunteer who signs a sheet again stays active.
- **Dormant or never-onboarded people:** they restart at the first stage, on both the stage and
  the status field. See [Returning people](#returning-people), rule 3.
- **Likely matches:** write nothing until a person decides. Then either link the sign-in to the
  existing record or treat it as new.
- **Unreadable rows:** write nothing. List them so someone can fix them from memory.

Confirm what was written, with links, and the rows still waiting on a person.

---

## Mode 2: Who's stuck

Use it weekly, or before a launch: "who's stuck in onboarding?"

### 1. Read the list
Everyone between the first stage and Active. Leave out people at the parked stage
(`Dormant: not onboarded`) and say how many you left out. If the board you're reading hides people
some other way (a status, a word in the notes, a blank stage), say so: see
[Returning people](#returning-people), rule 2.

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

## Returning people

Someone you already know signs up again. Or you finally clear out an old list of people who signed
up and never finished. These rules keep one record per person and stop returners from vanishing.
Each one has a check you can run.

### 1. Park people. Don't delete them or move them out
People who never finished today's onboarding (an old signup list, people carried over from a
system you replaced) go to one named final stage: **Dormant: not onboarded**. Not deleted, not
moved to a separate archive table, and not a checkbox sitting next to a stage that's no longer true.

A separate table breaks the links to the person, their past work, your funnel reports and your
dedupe. When they come back, they get a second record. A flag beside a wrong stage means every
automation has to read two fields to know where someone is.

**Check:** look for an archive table, a "legacy" or "inactive" checkbox, or records deleted in
bulk. Each one should be the Dormant stage instead.

### 2. Boards filter on stage, and nothing else
The board that shows your team who needs action should decide who to show from the stage field
alone. Makeshift filters pile up: a membership status, a magic word in the notes, a blank stage.
Each one hides people, and the next person to touch the board can't see it.

**Check:** open the board's filter and list every condition. Replace anything other than stage
with a named stage.

### 3. A returner starts at the front of today's flow
If a Dormant or never-onboarded person signs up again, or writes back "I'm still in", put them
where a brand-new person starts. Set the stage field and the status field. The common bug: the
repeat-signup path only fills blank fields, so an old "Inactive" status survives the new signup,
the board hides the person, and they sign up and vanish.

People who finished onboarding and only stepped away are different. They don't restart. They get
a re-check: confirm their details and whether their paperwork still counts (rule 6), then back to
Active. That's why guardrail 3 still holds. Nobody who finished onboarding moves backwards.

**Check:** run a test signup as a Dormant person who still has an old "Inactive" status. Both
fields should reset, and the person should show up on the board. Then run one as an Active person
and confirm nothing moves.

### 4. The newest answer wins, and the old one is logged
On a repeat submission, a changed answer replaces the old value. The old value stays on the
submission record, which is the history. A blank answer never erases anything.

Some fields keep their first value on purpose: the original join date (tenure), the first
referral source (where they came from), and stage and status for people who are already active.
A new email becomes the primary address. The old one is kept as a secondary, never deleted.

**Check:** submit twice as the same person. Change one answer and leave another blank. The changed
field updates, the blank one doesn't, the join date and referral don't, and the first submission
still shows the old value.

### 5. Dedupe by person, never by submission
One person, one record. Each submission is its own intake row, linked to that person. A replay
guard keyed on the submission stops the same submission from running twice, but it can't catch a
second submission from the same person.

**Check:** send two different submissions from one email. You should get one person with two
linked intake rows. Replaying one submission twice is a different test, and passing it proves
nothing about this one.

### 6. Whether old evidence still counts is a decision
Example: does an agreement or waiver signed in your old system count for a returner? Pick an
answer, and write down who decided and when. Put it in the setup as a named switch
(`old_evidence_counts`) set to that decision. Never assume it quietly, in either direction.

**Check:** find the switch and the note of who decided. If either is missing, it hasn't been
decided. Ask before the first returner reaches the paperwork stage.

### 7. One person, many cycles
For people who come back each cycle (candidates, a seasonal cohort, a yearly program), the person
record stays the same and each cycle gets its own record. Restarting means a new cycle record,
which starts at the front on its own. Close every past cycle at a final phase so it drops off the
boards. Don't leave the phase blank.

**Check:** filter to past cycles. Every one should show a final phase.

### 8. Read the triggers before a bulk park
Before you move hundreds of records to a new stage or phase, list every automation that watches
that field and the values it fires on. Say one seeds a checklist when a record reaches either of
two late phases, but not the final one. Writing the final phase directly is safe. Stepping each
record through the phases in between fires it once per record.

**Check:** write the list down before the move: automation, field, values it fires on, and whether
your move passes through them. Write the final value in one step, and try it on two or three
records first.

### 9. Each parked record says why it moved
Put one dated line at the top of the record's notes: what it was before, the rule that moved it,
and who approved it. Old notes stay below it. Anyone who opens the record can see why it moved
without hunting for a change log.

```
Dec 13 · was Approved / Inactive · parked as Dormant: never finished onboarding · approved by Dana
```

**Check:** open three parked records at random. Each starts with that line.

### 10. After a park, account for everyone left on the board
Count the board before and after. List the cards still there and sort them into groups, such as
"new, waiting on us" and "invited, waiting on them". The cleanup isn't done until every card left
has a reason to be there.

**Check:** a before count, an after count, and a group for every remaining card. A card with no
group is the next bug.

---

## Reporting

### Parking people moves your numbers. Say so
If a funnel number counts by status, parking people changes it. Say so on the next report, for
example: "Fewer people in onboarding this week because we parked people who never finished, not
because anyone dropped out." Otherwise a cleanup reads as a drop.

**Check:** the first report after a park carries that line.

### Old activity data points the way. It doesn't set deadlines
Counts taken from old records (join dates, stage history) can guide a decision. They don't set a
gate or a deadline on their own. Every time you use them, give the source, how many rows, and how
many values were blank.

**Check:** every number from old records has those three next to it.

---

## Guardrails (each one exists because breaking it once cost someone a record, a booking or a seat)

1. **The click is the judgment.** Never approve, clear, decline or mark attendance for anyone.
   Those are a decider's or a host's clicks.
2. **Never create a person to fix a match.** An unmatched email is usually the same person with a
   new address.
3. **Never move a known person backwards.** A repeat signup is history, not a reset. The one
   exception is someone who never finished onboarding: they restart at the front (Returning
   people, rule 3).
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
Version 1.1 · 2026-12-15 · [What changed](CHANGELOG.md). If your copy is older, download the zip
again and re-upload it._
