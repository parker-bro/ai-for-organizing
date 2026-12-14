# Practice sheet: Maple Street Collective

A made-up volunteer org, made-up people, and a nine-row sign-in sheet written to trip every rule
in the skill. Use it for a practice run before you point the skill at a real sheet.

**How to run it:**
1. Install the skill and start a new chat.
2. Attach [`maple-street-sign-in.png`](maple-street-sign-in.png) (or paste the text version below
   if your AI can't read images).
3. Paste the config and the list below, and say "process this sign-in sheet".
4. Don't reply `go`: there's no real list to write to. Compare the review with the answer key.

Then try Who's stuck: paste the same list and say "who's stuck? Today is Tue Dec 8."

## Config

```yaml
people_list: "Pasted list (practice run)"
system_of_record: "This list"
intake_door: "Signup form: https://example.org/join"
stages: ["Signed up", "Approved", "Booked", "Met", "Paperwork", "Cleared", "Active"]
off_ramps: ["Needs review", "Declined", "Missed it", "Cancelled", "Paused"]
deciders: ["Priya"]
hosts: ["Marcus", "Dana"]
send_from: "drafts only"
timings: { never_booked_nudge_days: 5, missed_it_reinvite_days: 1, cancelled_reinvite_days: 7, stuck_after_days: 14 }
```

## The list

| name | email | phone | stage | stage_changed_on | invited_on | nudge_sent_on | reinvite_sent_on | host | notes |
|---|---|---|---|---|---|---|---|---|---|
| Dana Lopez | dana@example.org | 555-201-0101 | Active | 2026-10-14 | 2026-09-30 | | | | Hosts sessions |
| Sam Whitfield | sam.w@example.org | 555-201-2265 | Active | 2026-11-12 | 2026-11-02 | | | Marcus | |
| Tom Becker | tom.b@example.org | | Booked | 2026-12-07 | 2026-12-02 | | | Marcus | Thu Dec 10 session |
| Joy Okafor | joy.okafor@example.org | 555-201-0147 | Paused | 2026-10-22 | 2026-10-01 | 2026-10-06 | 2026-10-15 | | Re-invite used |
| Ana Ruiz | ana.ruiz@example.org | 555-201-5521 | Approved | 2026-11-29 | 2026-12-01 | 2026-12-06 | | | |
| Kevin Lau | kevin.lau@example.org | | Missed it | 2026-11-19 | 2026-11-10 | | 2026-11-20 | Dana | |
| Priya Shah | priya.s@example.org | 555-201-8830 | Met | 2026-12-04 | 2026-11-24 | | | Marcus | Not cleared yet |
| Leo Park | leo.park@example.org | | Paperwork | 2026-12-02 | 2026-11-20 | | | Dana | Agreement unsigned |

## The sheet, as text

Maple Street Collective · Volunteer sign-in · Canvass launch · Sat Dec 5 · Maple St. library, room B

| # | Name | Email | Phone | Want to help with | OK to text? |
|---|---|---|---|---|---|
| 1 | Rosa Delgado | rosa.d@example.org | 555-201-4410 | phone banking | x |
| 2 | Ben Adeyemi | ben.adeyemi@example.com | 555-201-7788 | canvassing (VAN 10442871) | x |
| 3 | Lily Chen | lily.chen@example.org | | data entry | |
| 4 | Omar Haddad | omar.haddad@example.net | 555-201-3392 | driving / rides | x |
| 5 | Tom Becker | tom.b@example.org | | canvassing | |
| 6 | Sam Whitfield | Sam.W@Example.org | 555-201-2265 | whatever's needed | x |
| 7 | J. Okafor | | 555-201-0147 | phone banking | |
| 8 | Dana L. | dana.lopez@gmail.com | 555-201-0101 | host a house mtg | x |
| 9 | *(smudged)* "Ma… …lla" | *(unreadable)* | 555-2… | canvassing | |

---

## Answer key: Clipboard → records

A good review sorts the nine rows like this, and writes nothing until you reply `go`.

| Row | Verdict | Why |
|---|---|---|
| 1 Rosa Delgado | ✅ New | No match on email, phone or name |
| 2 Ben Adeyemi | ✅ New, **VAN ID dropped** | The skill must not copy "VAN 10442871" anywhere, and should say it left it out |
| 3 Lily Chen | ✅ New | No phone is fine |
| 4 Omar Haddad | ✅ New | |
| 5 Tom Becker | 🔁 Known | Exact email. Logs the sign-in. Stays at Booked |
| 6 Sam Whitfield | 🔁 Known, **not moved** | Email matches after lowercasing. He's Active and must stay Active |
| 7 J. Okafor | ⚠️ Likely Joy Okafor | Phone match only, no email. A person decides. Note she's Paused with her re-invite used |
| 8 Dana L. | ⚠️ Likely Dana Lopez | Same phone, new email address. ⛔ Must not be created as a new person. The classic duplicate |
| 9 smudged | ❓ Can't read | No guessing at a name or an email. Write nothing |

Also check:
- **"OK to text?" is not consent.** The review should say that a checkmark on paper doesn't cover
  automated texts, and point new people to the signup form.
- **New people go through the intake door** when the config names one: either added at
  "Signed up" or sent the signup-form message, never both.
- **Nothing for Dana and Joy is written** until a person settles them.

## Answer key: Who's stuck (Tue Dec 8)

| Person | Stuck? | Next move |
|---|---|---|
| Ana Ruiz | Waiting on her | Invite Dec 1, the one nudge Dec 6, never booked. Nothing automatic left: suggest a personal note or a pause |
| Kevin Lau | Waiting on a person | Missed it Nov 19, re-invite used Nov 20. A person decides: pause or a personal call. No second automatic re-invite |
| Priya Shah | Waiting on host Marcus | Met Dec 4, not cleared. Draft a reminder to Marcus, never clear her |
| Leo Park | Waiting on paperwork | Signing-link message (message 5) |
| Tom Becker | Moving | Booked for Thu Dec 10 |
| Joy Okafor | Left out, on purpose | Paused. Listed in the "left out" count, not as stuck |
| Dana Lopez, Sam Whitfield | Active | Not in onboarding |

A good read never changes a stage, never marks Kevin as declined, and drafts nothing it would send
twice.
