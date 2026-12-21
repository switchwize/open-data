# SwitchWize open data

Daily files from SwitchWize, a free U.S. rate and fee comparison site. Rates are read from each bank's own page. No bank pays to be listed or ranked.

Last updated: 2026-12-21

## Files

| File | What it holds | Rows | Page with the same numbers |
|---|---|---|---|
| [Savings Rate Standstill](latest/rate-standstill.csv) | One row per savings bank: days at the current standard rate, raises, cuts and the last change date. | 25 | [/rate-standstill](https://www.switchwize.com/rate-standstill) |
| [Savings Rate Index](latest/savings-rate-index.csv) | The average standard savings rate across verified banks, one row per day. | 75 | [/savings-rate-index](https://www.switchwize.com/savings-rate-index) |
| [Bank Gap Index](latest/bank-gap-index.csv) | How far the best savings rate sits above the national average, and what the gap costs a saver in a year. | 7 | [/bank-gap-index](https://www.switchwize.com/bank-gap-index) |
| [Fed hike pass-through](latest/fed-hike-pass-through.csv) | How much of each Fed rate move banks passed on to savers. | 95 | [/fed-hike-tracker](https://www.switchwize.com/fed-hike-tracker) |
| [Fed Day Scoreboard](latest/fed-scoreboard.csv) | Which banks passed each 2026 Fed move on to savings and 1-year CD rates, and how fast. | 323 | [/fed-day-scoreboard](https://www.switchwize.com/fed-day-scoreboard) |
| [CD versus Treasury spread](latest/cd-treasury-spread.csv) | Best and middle CD rates against the Treasury yield for the same term. | 4 | [/cd-vs-treasury](https://www.switchwize.com/cd-vs-treasury) |
| [Bank deposit spread](latest/bank-deposit-spread.csv) | What U.S. banks earn on what they hold against what they pay on deposits, by bank size, each quarter, from FDIC filings. | 215 | [/research/bank-deposit-spread](https://www.switchwize.com/research/bank-deposit-spread) |

Each file is in `latest/`. A dated copy of every day's files is kept in `snapshots/`, so you can see how a number changed.

## Use it

The files are licensed under [Creative Commons Attribution 4.0 (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). You may copy, share and build on them, including for money, as long as you give credit. The full text is in [LICENSE](LICENSE). Please credit it like this:

`Source: SwitchWize (https://www.switchwize.com/data-center)`

Column meanings are in [DATA-DICTIONARY.md](DATA-DICTIONARY.md). The site's own terms are at https://www.switchwize.com/terms.

## What to know before you use it

- These are rates read from bank pages on the date shown. They change often. Check the bank before you act.
- Savings figures are standard rates. Promotional and new-money-only rates are left out.
- The files are the same ones served at https://www.switchwize.com/data-center, copied here so you can fetch history in one place.

Questions or corrections: research@switchwize.com. Published by the SwitchWize Research Desk.
