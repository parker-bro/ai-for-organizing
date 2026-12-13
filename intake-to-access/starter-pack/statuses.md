# Status list

One stage per person at a time. Each stage has one owner of the next move, and one date that
proves the person is there. Copy this into your tracker as a single-select field.

## The path (seven stages)

| Stage | Means | Proof (a date on the record) | Next move belongs to |
|---|---|---|---|
| **Signed up** | The intake form or a sign-in sheet created their record | `signed_up_on` | A decider: approve or decline |
| **Approved** | A decider said yes; the invite went out | `invited_on` | Them: book a session |
| **Booked** | They picked a session | `booked_session` | Them: show up |
| **Met** | They came to the session or the call | `met_on` | The host: clear or decline |
| **Paperwork** | Cleared by the host, waiting on a signature | `cleared_on` | Them: sign |
| **Cleared** | Paperwork checks out; access is being granted | `paperwork_signed_on` | The system: send access |
| **Active** | They have access and a first assignment | `access_granted_on` | Nobody. They're in |

Skip any stage your flow doesn't use. A flow with no paperwork goes from **Met** to **Cleared**.

## The off-ramps (five)

| Status | Means | The one way back |
|---|---|---|
| **Needs review** | Their email matched zero or several records, or a likely duplicate | A person links the record or sends the intake form. Never create a new person to clear it |
| **Declined** | A decider or host said no | A personal note from a person. Nothing automatic |
| **Missed it** | Booked, didn't come | One automatic re-invite after 1 day |
| **Cancelled** | They cancelled or declined the invite | One automatic re-invite after 7 days |
| **Paused** | The one re-invite is used up, or they asked for time | A person decides when to reach out again |

**One automatic re-invite, ever,** across every off-ramp. After that, a person decides.

## The parked stage (one)

| Stage | Means | The one way back |
|---|---|---|
| **Dormant: not onboarded** | Never finished onboarding (an old signup list, or carried over from an old system). Final: boards leave it out | They sign up again or say they're still in. They restart at **Signed up**, on stage and status both |

Park people here. Don't delete them, move them to another table or tick a box beside a stage that
isn't true any more. The skill's [Returning people](../SKILL.md#returning-people) section has the
rules and a check for each.
