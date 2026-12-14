# Adapter: run the whole series from one spreadsheet

For teams that live in a spreadsheet (Google Sheets or Excel) and don't want docs.

| Tab | Holds |
|---|---|
| `Itinerary` | Series goals, decision rights, lock ladder, sessions (no dates) |
| `Inbox` | Proposed for the series: item, raised by, room test, outcome |
| `S1`, `S2`, ... | One tab per session: the run sheet on top, Reference below a blank row; the capture grid columns to the right |
| `Scoreboard` | A pivot of minutes and status by series goal, read from the session tabs |
| `Goals` | Key results and the measurability table |
| `Wraps` | One row per ask per session: verdict, owner, by, quote |

## Watch for

- **One screen still applies.** If a session tab's run sheet scrolls, move rows to Reference.
- **Time-formatted cells.** Format minutes as plain numbers so nobody types a clock time.
- **Formulas, not copies.** The scoreboard reads from the session tabs; never retype a total.
