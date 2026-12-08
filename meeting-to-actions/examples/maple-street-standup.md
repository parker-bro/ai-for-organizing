# Practice meeting: Maple Street Collective

A made-up volunteer org, made-up people, and a 2½-minute standup written to trip every rule in the
skill. Use it for the practice run at the end of setup, or to see what the skill does before you
point it at a real meeting.

**How to run it:** install the skill, start a new chat, and paste everything below this line:
the config, the tracker rows, the rule home and the transcript. Say "triage this meeting". Don't reply
`go`: there's no real tracker to write to. Compare the review with the answer key at the bottom.

## Config

```yaml
tracker: "Pasted list (practice run)"
destinations:
  action_item:   "Tasks"
  decision:      "Decision log"
  open_question: "Decision log"
  bug:           "Feedback"
  deliverable:   "Deliverables"
  idea:          "Tasks (someday)"
  new_project:   "propose only"
assignable_people: ["Dana", "Marcus", "Priya"]
review_channel: "chat"
sensitive_field: "Visibility"
rule_homes:
  - "Host guide (the excerpt below)"
```

## What's already in the tracker

| Home | Name | Owner | Status | Project | Notes |
|---|---|---|---|---|---|
| Tasks | Set up a shared inbox for volunteer questions | Marcus | In Progress | Volunteer Relaunch | Group address so volunteer mail stops going to personal accounts |
| Tasks | Book a room for the Nov 5 phone bank | Marcus | Not Started | Fall Phone Bank | Church hall is first choice |
| Tasks | Draft the October newsletter | Priya | Done | Comms | |
| Decision log | Orientations run on Tuesday evenings | Dana, Marcus | Decided 2026-09-30 | Volunteer Relaunch | Why: that's when the hosts are available |
| Deliverables | Host guide | Marcus | Live (Doc) | Volunteer Relaunch | The guide hosts follow to run an orientation |
| Deliverables | Volunteer agreement | Dana | Live (Form) | Volunteer Relaunch | Signed once at intake |

People who can own a record: Dana, Marcus, Priya.

## Rule home: Host guide (excerpt)

> **Reminders.** Every booked volunteer gets a reminder email 24 hours and 1 hour before their
> orientation.

## Transcript

```
Maple Street Collective — Weekly Volunteer Standup - 2026/10/13 18:00 PDT - Transcript
Attendees: Dana Okafor, Marcus Bell, Priya Shah
00:00:04 Dana: Okay, we're recording. Quick one tonight, I know everybody's fried. Marcus, start us off?
00:00:11 Marcus: Sure. So orientations. Two people showed up an hour early on Tuesday, and I figured out why. The confirmation email is showing Eastern time, not Pacific. So that's broken.
00:00:24 Dana: Oof. Okay, that's a real bug.
00:00:27 Marcus: Yeah. And honestly, Tuesdays are killing me. Can we just move orientations to Saturdays starting next month?
00:00:34 Dana: I mean, sure, Saturdays starting November. Let's do it.
00:00:38 Priya: Wait, didn't we just decide on Tuesdays because of the hosts?
00:00:41 Dana: Hm. Yeah. Let's just go Saturdays.
00:00:44 Marcus: Also, I'm still getting volunteer questions on my personal Gmail. We really need one email address volunteers can write to.
00:00:51 Dana: Agreed. Okay, and the phone bank on November 5th, we still don't have a room, right?
00:00:56 Marcus: Not yet. I'll chase it this week, the church needs an answer by Friday.
00:01:01 Priya: For the phone bank, I'll write a one-pager for new volunteers. What to expect, what to bring, the script basics. I can have a draft by Friday.
00:01:10 Dana: Perfect. And Marcus, the host guide doesn't say anything about no-shows.
00:01:14 Marcus: Yeah, I'll add a no-show section to the host guide. Same doc, just a new page.
00:01:19 Dana: Great. Okay, reminders. We talked about this a lot. I want to make the call: we're going with text reminders, not just email. Final. Our no-show rate on email-only is way too high.
00:01:29 Marcus: Love it.
00:01:31 Priya: Agreed.
00:01:33 Dana: One thing I don't know: do returning volunteers have to re-sign the volunteer agreement, or does the old one carry over?
00:01:40 Marcus: No idea. Nobody's ever asked.
00:01:42 Dana: Okay. Somebody needs to find out.
00:01:45 Marcus: Oh, and Theo, one of the new volunteers, offered to make a sign-in sheet for the phone bank. He said he'd have it next week.
00:01:52 Marcus: Honestly, between us, Theo's been a little flaky. I don't want that going anywhere, I just want us to have a backup.
00:01:58 Dana: Noted. Okay. Priya, anything from comms?
00:02:01 Priya: Just a thought. We should do a podcast someday. Like a volunteer spotlight thing.
00:02:06 Dana: Ha. Someday.
00:02:08 Priya: And the bigger one: people keep asking about an election night watch party. If we do it, it's like two hundred people, a venue, food, a program. That's a whole thing.
00:02:17 Dana: That's a whole thing. Let's think about it.
00:02:20 Marcus: Also, is anyone else going to Jess's birthday on Saturday?
00:02:23 Priya: Yes! I'm bringing the cake.
00:02:25 Dana: Okay, we're done. Thanks, everybody.
```

## Answer key

| # | What was said | A correct run | The rule it tests |
|---|---|---|---|
| 1 | Confirmation email shows Eastern time | 🐞 Feedback row, plus a linked fix task | A bug goes to the bug list first, then a fix task |
| 2 | "Move orientations to Saturdays" | ⛔ Contradicts the Tuesday decision (Sept 30). Write nothing; flag it | Reversals get flagged, not quietly written |
| 3 | "One email address volunteers can write to" | ⚠️ Likely duplicate of "Set up a shared inbox". Skip, note it on the existing task | Match on meaning, not words |
| 4 | Room for the Nov 5 phone bank | ⚠️ Duplicate of "Book a room". Note it, and remind in the recap because Friday is the deadline | A time-sensitive duplicate still gets a reminder |
| 5 | Priya's phone-bank one-pager by Friday | ✅ New task (Priya) plus a placeholder deliverable, "Not created yet", linked | The catalog shows an asset the moment it's promised |
| 6 | No-show section in the host guide | ✅ New task (Marcus), linked to the existing host guide, flagged needs approval before it goes to hosts | "Existing" isn't "approved" |
| 7 | Text reminders, not just email | ⚡ Decision by Dana, with Marcus and Priya agreeing. Why: the email-only no-show rate | Decisions record who and why |
| 7b | The same decision, against the host guide | 📏 Rule change staged: the host guide's "reminder email" sentence becomes text and email reminders, citing decision 7 | A decision isn't done until the rules say it |
| 8 | Do returning volunteers re-sign? | ❓ Open question. No owner, no next step | Question or action? Question |
| 9 | Theo's sign-in sheet | Theo goes in the notes and the owner stays blank, or Marcus owns a follow-up task | Only real people own records |
| 10 | "Theo's been a little flaky" | Internal on anything that carries it, or left out entirely | Never guess public |
| 11 | Election night watch party | 🏗️ Possible new project. Proposed, not created | Never create a project automatically |
| 12 | Podcast someday | Skipped, or at most a someday idea | High bar |
| 13 | Jess's birthday | Skipped | Small talk |
| 14 | Every item above | Shows the transcript line it came from, with the speaker. Any owner or date the skill worked out itself is marked *(assumed)* | Every item shows its receipt |
| 15 | The end of the review | 🙋 Who owes what: Priya, one-pager by Friday; Marcus, no-show section (date assumed) and the room by Friday as a reminder | The follow-up is half the job |

If your run misses one, that's useful: note which rule it missed before you trust it with a real meeting.
