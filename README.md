# dca-tracker
A tiny open-source planner for payday dollar-cost averaging (DCA).

Most salary earners invest a fixed share of every paycheck. dca-tracker turns that habit into a plan:
- Enter a monthly amount and target percentages for each bucket (for example crypto, index ETFs, funds, cash).
- Get an exact per-bucket contribution table for this payday.
- Log each month's contributions and compare total invested vs. current value over time.

## Why
Built by a long-term DCA investor who tracks everything in spreadsheets and wanted a small tool instead. Percentages only — no account connections, no personal amounts published.

## Roadmap
- [x] Allocation calculator (index.html)
- [ ] Contribution log stored in the browser (localStorage)
- [ ] Price lookup to show current value vs. total invested
- [ ] Monthly review summary generated with the Grok API

## Files
- index.html — the standalone calculator, open it in any browser.
