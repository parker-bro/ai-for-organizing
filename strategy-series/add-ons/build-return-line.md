# Add-on: the build-return line

For teams that build their own tools (automations, trackers, AI workflows) to buy back time. Every
build states one line:

```
returns <h>/wk → <role> · upkeep <h>/wk → <role> · build <h> · basis: estimate | measured
```

**Net hours a week = returned − upkeep − (build ÷ 13).** Thirteen is the weeks in a quarter, so the
build cost is paid back over one quarter. Net must be above zero within a quarter.

## Rules

- **A build that serves a paused program returns 0.**
- **Say the basis.** Estimate until it's measured; switch the label when it is.
- **Review at the quarterly check-in**, one row per build.
- **Failing the test is allowed.** A build can still be worth doing as R&D. It just isn't counted as
  time bought back.

## Example (fictional)

`returns 3 h/wk → producer · upkeep 0.5 h/wk → ops lead · build 13 h · basis: estimate`
Net = 3 − 0.5 − 1 = 1.5 hours a week.
