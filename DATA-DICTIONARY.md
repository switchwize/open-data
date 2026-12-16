# Data dictionary

Column names are copied from the files themselves, so this list cannot drift from them. Each section links to the page that explains the numbers and the method.

## Savings Rate Standstill (`rate-standstill.csv`)

One row per savings bank: days at the current standard rate, raises, cuts and the last change date.

Columns, in order:

- `bank_id`
- `bank`
- `product`
- `standard_apy_percent`
- `days_at_rate`
- `days_is_minimum`
- `changes`
- `raises`
- `cuts`
- `last_change_date`
- `first_seen`
- `last_seen`
- `below_index_bps`
- `extra_dollars_per_year_on_10000`

Definitions and method: https://www.switchwize.com/rate-standstill

## Savings Rate Index (`savings-rate-index.csv`)

The average standard savings rate across verified banks, one row per day.

Columns, in order:

- `date`
- `index_apy_pct`
- `deposit_weighted_apy_pct`
- `median_apy_pct`
- `highest_apy_pct`
- `lowest_apy_pct`
- `institutions`
- `fed_funds_midpoint_pct`
- `origin`
- `snapshot_id`

Definitions and method: https://www.switchwize.com/savings-rate-index

## Bank Gap Index (`bank-gap-index.csv`)

How far the best savings rate sits above the national average, and what the gap costs a saver in a year.

Columns, in order:

- `month`
- `index_value`
- `national_avg_apy`
- `top_avg_apy`
- `gap_points`
- `banks_tracked`

Definitions and method: https://www.switchwize.com/bank-gap-index

## Fed hike pass-through (`fed-hike-pass-through.csv`)

How much of each Fed rate move banks passed on to savers.

Columns, in order:

- `institution_id`
- `institution_name`
- `baseline_apy`
- `latest_apy`
- `change_bps`
- `pass_through`
- `status`
- `days_to_first_move`
- `latest_reading_stale`
- `yield_durability_score`
- `yield_durability_tier`

Definitions and method: https://www.switchwize.com/fed-hike-tracker

## Fed Day Scoreboard (`fed-scoreboard.csv`)

Which banks passed each 2026 Fed move on to savings and 1-year CD rates, and how fast.

Columns, in order:

- `fed_move_date`
- `fed_move_bps`
- `product`
- `bank`
- `rate_before`
- `rate_now`
- `change_bps`
- `days_to_first_move`
- `first_move_date`
- `dollars_per_year_on_25000`
- `status`
- `last_reading`

Definitions and method: https://www.switchwize.com/fed-day-scoreboard

## CD versus Treasury spread (`cd-treasury-spread.csv`)

Best and middle CD rates against the Treasury yield for the same term.

Columns, in order:

- `term_months`
- `label`
- `cd_best_apy`
- `cd_best_bank`
- `cd_median_apy`
- `cd_bank_count`
- `treasury_yield`
- `treasury_date`
- `best_spread_bps`
- `median_spread_bps`
- `verdict`

Definitions and method: https://www.switchwize.com/cd-vs-treasury

## Bank deposit spread (`bank-deposit-spread.csv`)

What U.S. banks earn on what they hold against what they pay on deposits, by bank size, each quarter, from FDIC filings.

Columns, in order:

- `quarter_end`
- `size_group`
- `banks`
- `domestic_deposits_usd`
- `total_assets_usd`
- `avg_paid_on_deposits_pct`
- `interest_earned_on_assets_pct`
- `spread_pts`
- `median_bank_paid_pct`
- `median_bank_earned_pct`

Definitions and method: https://www.switchwize.com/research/bank-deposit-spread
