# Statistics, significance and formulas

Read this when the code computes a significance test, a Sharpe-ratio inference, a bootstrap or permutation null, or links attribution across periods. It expands the *Statistics and significance* section of SKILL.md and holds the formulas, so that tests can be pinned to them.

Sources are named so each formula can be checked against the original. Nothing here sets a significance threshold: the level is the user's choice, stated before the test runs.

## Calibrate the test under the null
- Before a test decides anything, simulate data in which the null is true and which otherwise looks like the real data (same length, cross-section, volatility and autocorrelation), run the exact test code on many draws, and measure how often it rejects at level alpha.
- The rejection rate should be alpha within Monte-Carlo error; over *M* draws its standard error is `sqrt(alpha * (1 - alpha) / M)`.
- A test that rejects too often is liberal and is fixed before use. One that rejects too rarely is conservative: usable, with the loss of power stated.
- **Why**: two go/no-go criteria in an approved spec rejected too often, and this was found only when they were prototyped on null data.
- **Verification**: the calibration script prints the empirical rejection rate and ends in PASS or FAIL against a band stated in standard errors.

## Overlapping observations
- An *h*-period return sampled every period shares *h* - 1 periods with its neighbor. Under the null the errors follow a moving average of order *h* - 1, and a plain standard error is too small (Hansen and Hodrick, 1980).
- Three honest options: sample without overlap; keep the overlap and use HAC standard errors (Newey and West, 1987) with at least *h* - 1 lags; or use a block bootstrap.
- In statsmodels: `sm.OLS(y, X).fit(cov_type="HAC", cov_kwds={"maxlags": h - 1})`.
- Anchored expanding folds are overlap in another form. Each fold contains the previous one, so the fold means are nearly the same number, their standard deviation is tiny, and a t-statistic across folds is inflated. Folds answer "is the sign stable across regimes", not "is the mean different from zero".
- For an information coefficient measured once per rebalance: `t = mean(IC) / (std(IC, ddof=1) / sqrt(n))` with n - 1 degrees of freedom. If the forward-return horizon is longer than the rebalance interval, the ICs overlap too and need HAC errors.
- **Why**: a mean t-test over anchored expanding folds was read as conservative and was the opposite.
- **Verification**: on simulated null data with the same overlap, the test rejects at about the nominal rate (previous section).

## A null built by simulation or permutation
- The null strategy differs from the real one only in skill. It pays the same costs and has the same turnover and holding persistence.
- An i.i.d. random signal drawn every bar trades far more than a persistent signal, loses to costs, and any persistent signal beats it: the p-value comes out as zero and means nothing.
- For a cross-sectional strategy, permute the asset labels of the real score matrix (one permutation per draw, held fixed through time). Each score path keeps its persistence and the cross-section keeps its shape; only the link between a score and that asset's returns is broken.
- For dependence through time, resample blocks, not single observations: the moving-block bootstrap (Kunsch, 1989) or the stationary bootstrap (Politis and Romano, 1994). The `arch` package implements both (`arch.bootstrap`).
- Report a Monte-Carlo p-value as `(1 + count(null >= observed)) / (M + 1)`, which cannot be zero.
- **Why**: an i.i.d. per-bar null that ignored the strategy's turnover returned p = 0 for a signal that had not earned it.
- **Verification**: the null draws' mean turnover and cost drag match the real strategy's within a stated tolerance; the p-value is never exactly 0.

## Direction, effect size and confounds
- Read a p-value with the sign of the effect. A two-sided test with a small p-value and a hit rate below one half is evidence of a relationship in the wrong direction.
- Report the signed effect, the out-of-sample fit and the p-value together; none of them stands alone.
- In an event study, an effect on the variable the event itself sets is mechanical (a policy decision moves the policy rate the same day, whatever the statement says). To isolate what a feature of the event adds, control for the surprise in the decision and prefer a target the event does not set.
- One canonical event calendar drives the fetch, the alignment and the controls. After aligning, compare the sample size with the number of events that exist.
- **Why**: a large t-statistic turned out to be the decision, not the text; a calendar that mixed event types shrank the sample to under a third of the real events, and the join hid it as ordinary missing-feature drops.
- **Verification**: the aligned sample size is printed and asserted against the expected event count.

## Multiple testing
- Every configuration evaluated on the data is a trial: parameter sets, universes, signal variants, including the ones discarded. Count them with the same code that logs the runs. A setup or baseline record is not a trial.
- Family-wise error: Bonferroni (test each at alpha / N) or Holm's step-down procedure.
- False discovery rate: Benjamini-Hochberg, valid under independence or positive dependence; Benjamini-Yekutieli under arbitrary dependence.
- For a Sharpe ratio picked as the best of N, use the deflated Sharpe ratio below.
- **Why**: a spec stated a trial total that was off by one because a setup record was counted by hand.
- **Verification**: the trial count in the report is produced by code and equals the number of logged runs.

## Sharpe ratio inference

All Sharpe ratios in these formulas are per period (not annualized). `T` is the number of return observations, `g3` the skewness and `g4` the kurtosis of returns with the normal equal to 3. `Phi` is the standard normal CDF.

Standard error under i.i.d. normal returns (Lo, 2002):

```
se(SR) = sqrt((1 + SR**2 / 2) / T)
```

Probabilistic Sharpe ratio, the probability that the true Sharpe exceeds a benchmark `SR_star` (Bailey and Lopez de Prado, 2012):

```
PSR(SR_star) = Phi( (SR - SR_star) * sqrt(T - 1)
                    / sqrt(1 - g3 * SR + (g4 - 1) / 4 * SR**2) )
```

Deflated Sharpe ratio (Bailey and Lopez de Prado, 2014): the PSR measured against the Sharpe expected from the best of N independent trials when the true Sharpe is zero.

```
SR_0 = sqrt(V) * ( (1 - g) * Phi_inv(1 - 1 / N) + g * Phi_inv(1 - 1 / (N * e)) )
DSR  = PSR(SR_0)
```

`V` is the variance of the per-period Sharpe estimates across the trials, `g` is the Euler-Mascheroni constant (about 0.5772) and `e` is Euler's number. The expression for `SR_0` is an approximation for N well above 1 and is undefined at N = 1; with a single trial, report the PSR.

Annualizing with autocorrelation (Lo, 2002): for returns with autocorrelations `rho[k]`, aggregating `q` periods multiplies the Sharpe ratio by

```
eta(q) = q / sqrt( q + 2 * sum_{k=1}^{q-1} (q - k) * rho[k] )
```

which equals `sqrt(q)` only when every `rho[k]` is zero. With positive autocorrelation, `sqrt(q)` overstates the annualized Sharpe.

Arithmetic and geometric conventions: the compound growth rate is about `mu - sigma**2 / 2`, so CAGR over volatility is about `SR - sigma / 2` in annual terms. PSR and DSR take the arithmetic definition.

- Feed the formulas per-period Sharpe ratios; an annualized one makes every probability wrong.
- `pandas.Series.kurt()` and `scipy.stats.kurtosis()` return excess kurtosis by default (normal = 0). Add 3 before using it as `g4`.
- Trials that are correlated count for fewer than N independent ones; for a given `V`, using the raw count makes the deflation stricter, not looser.
- **Why**: a PSR written from first principles had a wrong kurtosis term and a DSR a wrong mean term; both passed ordinary tests and failed a hand-computed one. A project that mixed arithmetic Sharpe with CAGR over volatility could not compare its own numbers.
- **Verification**: one hand-computed test per formula, to near machine precision. Limit checks: PSR with `g3 = 0`, `g4 = 3` uses the i.i.d. normal standard error with T - 1 in place of T; `eta(q) = sqrt(q)` when all `rho[k]` are zero; DSR falls as N rises.

## Linking attribution across periods (Carino)

Single-period arithmetic effects (allocation, selection, interaction) sum to that period's active return `Rp[t] - Rb[t]`, but they do not sum across periods to the cumulative active return, because returns compound. Carino's logarithmic linking scales each period's effects:

```
k[t] = (ln(1 + Rp[t]) - ln(1 + Rb[t])) / (Rp[t] - Rb[t])      # 1 / (1 + Rp[t]) when Rp[t] == Rb[t]
k    = (ln(1 + Rp) - ln(1 + Rb)) / (Rp - Rb)                  # Rp, Rb cumulative; same limit rule
linked_effect[t] = (k[t] / k) * effect[t]
```

Summed over periods and effects, the linked effects equal `Rp - Rb`.

- **Why**: linking coefficients rounded by hand in a test plan were wrong in two places.
- **Verification**: assert `sum(linked effects) == Rp - Rb` to a tolerance derived from the inputs; expected values come from code, not hand arithmetic.

## Sources
- Hansen, L. P. and Hodrick, R. J. (1980), "Forward Exchange Rates as Optimal Predictors of Future Spot Rates", *Journal of Political Economy*.
- Newey, W. K. and West, K. D. (1987), "A Simple, Positive Semi-definite, Heteroskedasticity and Autocorrelation Consistent Covariance Matrix", *Econometrica*.
- Kunsch, H. R. (1989), "The Jackknife and the Bootstrap for General Stationary Observations", *Annals of Statistics*.
- Politis, D. N. and Romano, J. P. (1994), "The Stationary Bootstrap", *Journal of the American Statistical Association*.
- Lo, A. W. (2002), "The Statistics of Sharpe Ratios", *Financial Analysts Journal*.
- Bailey, D. H. and Lopez de Prado, M. (2012), "The Sharpe Ratio Efficient Frontier", *Journal of Risk*.
- Bailey, D. H. and Lopez de Prado, M. (2014), "The Deflated Sharpe Ratio: Correcting for Selection Bias, Backtest Overfitting and Non-Normality", *Journal of Portfolio Management*.
- Carino, D. R. (1999), "Combining Attribution Effects Over Time", *Journal of Performance Measurement*.
- Benjamini, Y. and Hochberg, Y. (1995); Benjamini, Y. and Yekutieli, D. (2001); Holm, S. (1979).
