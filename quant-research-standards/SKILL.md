---
name: quant-research-standards
description: Methodology standards for quantitative-finance research code, each with a mechanical check — point-in-time data and look-ahead, return and weight mechanics, calendars and annualization, significance tests and multiple testing, reproducible results, and vendor data ingestion. Use whenever writing, reviewing or debugging a backtest, signal, factor, portfolio return calculation, performance or risk statistic, attribution, significance test, or code that pulls market, macro or fundamental data from a vendor API — even if the user doesn't mention methodology, bias or statistics. These are standing rules applied silently while the code is written; to have a thesis or backtest challenged in conversation, use roast-me instead.
---

# Quant Research Standards

Operating rules for research code whose output is a number someone will trust: a backtest, a signal, a performance statistic, a p-value. Each rule comes from a recorded failure; its section ends with **Why** (the failure) and, where it can be checked mechanically, **Verification** (the test, assertion or grep that proves the rule held). Apply them while writing the code, without being asked, and say which verifications ran.

This is about research correctness, not investment advice. Code-level Python rules (pass the as-of date in, NaN handling, cache keys, PASS/FAIL checks) live in `python-standards` and are not repeated here.

Two references load on demand:
- [references/vendor-data.md](references/vendor-data.md) — when the code calls an external data API or loads a vendor file.
- [references/statistics.md](references/statistics.md) — when the code computes a significance test, a Sharpe-ratio inference, a bootstrap or permutation null, or links attribution across periods. Formulas are there.

## Point-in-time and look-ahead

### Every value has an availability date
- An observation has two dates: the period it describes and the date it became known (release, filing, publication). A decision at *t* uses rows whose availability date is ≤ *t*; the period date alone is not enough.
- Filter by availability date first, then dedupe or merge. A step that keeps "the latest" record per period stamps old periods with a newer date, and an as-of filter applied afterwards drops them.
- One series, one vintage policy: as first reported or as revised, stated in the output, never mixed.
- Universe membership is a function of the date, built from the constituents known then, including names that later delisted or were acquired.
- **Why**: fundamentals came out two years stale under an as-of filter because a newest-filing merge ran before it; nothing raised.
- **Verification**: truncation test — rerun with the input cut at date T and assert every output dated ≤ T is identical to the full run. A known delisted instrument appears in the universe on a date it traded.

### Fills, windows and fits look backward only
- `bfill()` is a look-ahead leak by construction, and so is `interpolate()` between two points. Fill gaps with `ffill(limit=n)` and state *n*.
- Rolling statistics, z-scores, winsorization bounds and fitted parameters used at *t* are computed from data ≤ *t*. A full-sample mean or a `center=True` window is a leak.
- A signal computed from bar *t* earns the return that starts after bar *t*: lag it explicitly (`shift(1)`) and state the execution assumption.
- **Why**: a backfill on a time series gave earlier dates values from their own future, and nothing in the output shows it.
- **Verification**: perturbation test — change the data after *t* and assert outputs ≤ *t* are unchanged. Grep `bfill`, `interpolate`, `center=True` and `shift(-`. Add one extra period of lag: a result that disappears needs an explanation (a fast signal is one; same-bar information is the usual one).

### Timestamps mean one thing
- Normalize timestamps to one convention at the boundary (tz-aware UTC, or tz-naive in a named zone) and assert it. Derive the date or week bucket after converting, not before.
- Flooring timestamps to dates rejects collisions: two rows landing on one key is an error, not a merge.
- Fixtures copy the real source's time zone, dtypes and null conventions.
- **Why**: a tz-aware fixture against tz-naive vendor data passed every offline test and failed on the first live run.
- **Verification**: after load, assert `idx.tz` is the chosen one and `idx.is_unique`; at least one test runs on a captured real payload.

### Lookback windows get enough history
- Fetch from the first decision date minus the longest lookback any consumer needs, in trading days, with margin for holidays.
- Let starvation show: `rolling(L)` returns NaN until it has *L* observations. `min_periods=1`, or mapping NaN to "neutral", turns a starved indicator into a quiet wrong signal.
- Anchor by date label, not by position: `iloc[0]` is "90 days ago" only while the window is 90 days long.
- **Why**: a 200-day average computed on a 90-day fetch classified every trend as unknown, with no error.
- **Verification**: assert `len(history) >= max_lookback` before computing; count NaN or "unknown" signal values on the first decision date (expected: zero); re-audit every `iloc[0]` and `iloc[-n]` when a window changes.

## Returns and weights

### Missing is not zero
- No data means a null return, never 0.0: the first row of `pct_change`, a missing date, a halted instrument, a cash column with no series.
- Call `pct_change(fill_method=None)`. The older pandas default forward-fills prices first, so a gap becomes a 0.0 return followed by a multi-period return labeled as one period.
- Compute returns on the calendar of the thing being measured. Sample an added instrument (a benchmark, a hedge) on the portfolio's calendar; do not take the union of all dates and then `pct_change`.
- **Why**: 0.0 fabricates flat periods, so volatility reads low and windows count periods that never happened; pricing benchmark-only instruments into a shared table changed the portfolio's own returns through the new date gaps.
- **Verification**: count exact-zero and null returns per asset against what the calendar predicts; add an unrelated instrument with different trading days and assert the original returns are unchanged.

### Weights drift between rebalances
- Between rebalances holdings drift with returns: `w[i,t+1] = w[i,t] * (1 + r[i,t]) / (1 + r_p[t])`, with `r_p[t] = sum_i w[i,t] * r[i,t]`. Multiplying fixed target weights by every period's returns is a rebalance to target each period at no cost.
- Turnover at a rebalance is measured from the drifted weights, `sum_i |w_target[i] - w_drifted[i]|`; say whether the figure is two-way (that sum) or one-way (half of it). Costs are charged on it, and results are reported gross and net.
- Add trading mechanisms (bands, stops, overlays, a faster signal) one at a time, recording the turnover and cost each one adds.
- **Why**: frozen target weights hid a free constant-mix rebalance; separately, four stacked mechanisms turned the book over more than once a month, and none had been costed on its own.
- **Verification**: with rebalancing switched off, the portfolio value equals buy-and-hold, `sum_i w0[i] * prod_t (1 + r[i,t])`, to float tolerance; with cost set to zero, net equals gross.

### Risk limits are measured as stated
- A maximum-drawdown limit is measured against the running peak of the whole equity curve: `dd[t] = V[t] / max(V[:t+1]) - 1`.
- A stop that resets its high-water mark after each breach caps the episode, not the total: *k* breaches of size *d* compound to `1 - (1 - d)**k` (seven 15% episodes: 68%).
- **Why**: a drawdown stop with a resetting high-water mark let the cumulative drawdown reach several times the limit it was written to enforce.
- **Verification**: compute the maximum drawdown from the final equity curve, independently of the rule's internal state, and assert it against the stated limit.

### Reconciliations close
- Single-period arithmetic attribution effects do not add up across periods. Link them (Carino or another stated method, formula in [references/statistics.md](references/statistics.md)) and assert the linked effects sum to the cumulative active return.
- Derive a reconciliation tolerance from the bound of the upstream guard (for example the weights-sum check), not from a guessed constant, and write the guard as `if not abs(x) <= tol` so that NaN fails.
- Expected values in tests are computed in code, not by hand arithmetic.
- **Why**: hand-rounded linking coefficients in a test plan were wrong; `abs(x) > tol` lets NaN through.
- **Verification**: the residual check ends in PASS or FAIL (`python-standards`, *Checks end in a verdict*); feed it NaN and confirm FAIL.

## Conventions

### Annualization follows the data grid
- Periods per year come from the data: observed rows divided by years spanned, compared with the constant in use. No bare `252` inside a formula; one named constant, set where the grid is known.
- A calendar-day grid with forward-filled non-trading days has about 365 rows a year. Annualizing it with 252 understates the mean by 365/252 (about 1.45x) and the volatility by its square root (about 1.20x).
- Scaling volatility or a Sharpe ratio by the square root of periods per year assumes serially uncorrelated returns; with autocorrelation use the correction in [references/statistics.md](references/statistics.md).
- One Sharpe definition across engine, analytics and tests: arithmetic mean of excess returns over their standard deviation, with `ddof` and the risk-free rate stated. CAGR over volatility reads lower by about half the volatility and is not interchangeable with it.
- **Why**: a hard-coded 252 on a calendar-day vendor grid made a correct engine look wrong; mixing arithmetic Sharpe with CAGR over volatility broke the comparison against PSR and DSR.
- **Verification**: assert `len(r) / years_spanned` matches the annualization constant within a stated tolerance; grep `252`, `365`, `sqrt(12)` and `sqrt(52)`.

### Period arithmetic by date, not by row
- Cut month-end windows with `asof - pd.offsets.MonthEnd(12 * n)`, not `DateOffset(years=n)`: from 28 February the latter lands on 28 February of a leap year and admits the 29th as an extra point.
- A year-over-year change matches observations by date. `shift(12)` or `pct_change(12)` is a twelve-month change only on a complete monthly grid, and sources do skip a month.
- Resampling states its rule (last, mean or sum) and its label (period end).
- **Why**: a "12-month" window held 13 points; a "12-month" change spanned 13 months because the source never published one month.
- **Verification**: assert the number of points in the window equals the expected count; assert `idx.to_period("M")` is consecutive over the rows used.

### Factors are comparable across the cross-section
- A cross-sectional factor is a ratio, a yield, a spread or a change. A raw level (price, output, market value in local currency) ranks entities by size and currency. Where size is the factor, convert to one currency and say so.
- **Why**: raw levels entered a factor catalog and ranked entities by scale, not by the characteristic.
- **Verification**: every factor declares its unit, and none is an unconverted level.

## Statistics and significance

Details, formulas and library calls are in [references/statistics.md](references/statistics.md).

- Calibrate before trusting. A test that gates a decision is first run on simulated data where the null is true; its rejection rate at level alpha should be about alpha.
- Overlap inflates t-statistics. Overlapping windows, anchored expanding folds and multi-period returns sampled every period are not independent observations: test the non-overlapping per-period series, or use HAC (Newey-West) errors or a block bootstrap. Keep folds for sign and regime consistency.
- Test on the finest grid whose observations are honestly distinct: the daily return series of a strategy rather than a few dozen period summaries; one information coefficient per rebalance, with n - 1 degrees of freedom.
- A simulated null keeps everything the strategy has except the skill: the same costs, turnover and holding persistence. Permute asset labels of the real score matrix; an i.i.d. random signal per bar loses to costs and makes anything look significant.
- Read the direction with the p-value. A small two-sided p-value with a hit rate below one half is a significant relationship in the wrong direction.
- Count trials with the code that ran them and report the count beside the best result, with a deflated Sharpe ratio or a multiple-testing correction.
- Implement each statistic from its published source and pin it with a hand-computed test.
- After every join or alignment, print the sample size and compare it with the expected event count.
- **Why**: a mean t-test across anchored expanding folds was inflated, not conservative; an i.i.d. Monte-Carlo null returned p = 0; two approved go/no-go criteria over-rejected and were caught only when prototyped; two statistics written from first principles each had a wrong term; a join that "correctly dropped" rows hid a sample that had collapsed to under a third of its events.
- **Verification**: the null simulation's rejection rate matches the nominal level within Monte-Carlo error; the null strategy's turnover matches the real one's; the trial count printed equals the number of logged runs.

## Reproducibility of results
- Store a result with what produced it: as-of date, data vintage or file hash, parameters, seed, code version and trial count.
- Randomness comes from a seeded generator passed in (`np.random.default_rng(seed)`), not from global state.
- "Bit-identical" is a claim to prove. Floating-point reductions (`sum`, `mean`, `std`) can differ in the last bit between processes and machines. For scalars that are published or hashed, sum with `math.fsum` and round to a fixed precision where the artifact is written.
- Compare floats at a stated precision, never with `==`; that includes numbers returned by a vendor.
- Canonical formulas live in a committed reference file next to the code, not in a working note.
- Read results only when the run has finished (`python-standards`, *Batch jobs finish before you read them*).
- **Why**: a determinism claim backed by in-process unit tests failed when two real runs were hashed; a methodology note that was never committed vanished between sessions.
- **Verification**: hash the artifacts of two consecutive runs in fresh processes and compare; change the seed and confirm the result changes, then restore it and confirm it returns.

## Before reporting a result
- The truncation or perturbation test passes; the universe is point-in-time and includes dead names.
- Sample size is printed after each join and matches the expected count.
- No zero-filled returns; weights drift; turnover and costs are reported, gross and net.
- The annualization constant matches the observed rows per year; one Sharpe definition throughout.
- The significance test was calibrated under the null; the null paid the strategy's costs; the number of trials is stated; direction was read with the p-value.
- The evaluation window contains the events the conclusion is about. Read the artifact, not its summary.
- Every vendor identifier was verified live, and series received equal series requested ([references/vendor-data.md](references/vendor-data.md)).
- The result is stored with its as-of date, data vintage, parameters, seed and code version, and was reproduced from a clean run.
- Anything not checked is reported as not checked (`python-standards`, *Reporting checks*).
