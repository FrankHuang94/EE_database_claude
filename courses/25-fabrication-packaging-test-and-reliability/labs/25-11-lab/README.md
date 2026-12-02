# Lab 25-11 · Test Cost, Burn-In and Guard Bands

**Objective.** Price multisite testing, size a burn-in against a weak subpopulation and check it by Monte Carlo, set a guard band for an escape target, and see how process spread changes bin revenue.

**Chapter:** [25-11 · Test](../../chapters/25-11-test-ate-sort-burn-in.md)

## Background

§3.2 gave the cost per die $r(T_N + t_i)/N$ with $T_N = T_1[1 + (N - 1)(1 - \eta)]$. §3.4 modelled infant mortality as a weak fraction with Weibull shape $\beta < 1$, removed by a burn-in of $AF\,t_b$ use-equivalent hours. §3.3 defined escapes and overkill at a guard-banded limit, and §3.5 bin fractions and revenue.

## Files

- `testcost.py`: multisite time and cost, the weak-population burn-in model with a Monte Carlo check, bin fractions and revenue, and escapes and overkill by integration and Monte Carlo.
- `25-11-test-lab.ipynb`: the notebook for all four parts.

## Procedure

**Part 1 · Four sites or eight?** (notebook). With Example 25-11.1's tester rate, test time and index time, *predict* the eight-site multisite efficiency at which eight sites cost the same per die as four sites at 90%, then solve for it and plot cost per die against sites for several efficiencies.

**Part 2 · Burn-in** (notebook). For a 1% weak population with Weibull shape 0.3 and scale 100 h, *predict* the fraction removed by 1,200 use-equivalent hours, then compute it and confirm by Monte Carlo.

**Part 3 · Guard band** (notebook). For Example 25-11.6's population and tester, *predict* the guard band for 100 ppm escapes, then solve for it, confirm escapes and overkill by Monte Carlo at 40 MHz, and plot both against guard band.

**Part 4 · Process spread** (notebook). *Predict* how bin revenue changes when σ falls from 0.15 to 0.10 GHz, then compute it.

## Expected results

<!-- answer-key -->

| ID | Quantity | Value | Unit |
|---|---|---|---|
| Lab 25-11.a | eight-site efficiency for equal cost | 0.75 | |
| Lab 25-11.b | weak fraction removed, beta 0.3 | 0.878 | |
| Lab 25-11.c | guard band for 100 ppm escapes | 50.4 | MHz |
| Lab 25-11.d | bin revenue at sigma 0.10 GHz | 345 | $ |
| Lab 25-11.e | use-equivalent hours to remove 99% of the weak population | 1.62e4 | h |
| Lab 25-11.f | guard band for 100 ppm escapes, 10 MHz tester error | 22.9 | MHz |
| Lab 25-11.g | overkill at that guard band | 6.1 | % |
| Lab 25-11.h | revenue gain from σ 0.15 to 0.10 GHz | 4.1 | % |

The Monte Carlo burn-in fraction agrees with the closed form within 0.5%, and the simulated escapes and overkill at 40 MHz agree with the integrals within 5% (escapes) and 1% (overkill).

## Discussion

1. Part 1: eight sites pay only if efficiency stays above 75%. What usually limits efficiency on analog or RF parts?
2. Part 2: why does a shallow weak population make burn-in so expensive, and what else could reduce it?
3. Part 3: if tester error fell from 20 to 10 MHz, how would the guard band and overkill for 100 ppm change?
4. Part 4: what does the revenue gain from tighter process control imply about the value of a fab's process-control investment to its customers?

<details><summary>Answers to the discussion questions</summary>

1. Shared tester resources. Digital pins are plentiful and identical, but RF sources, digitizers, precision DC instruments and arbitrary waveform generators are expensive, so a tester has only a few, and they must be switched between sites. Those tests then run serially. Other limits: long settling and averaging times, site-to-site crosstalk on the load board, per-site calibration, and the board space and signal integrity for many RF paths. Multisite efficiency on RF parts is often well below that of digital parts for these reasons.
2. With shape 0.3 the weak parts' failure times spread over many decades. Many fail in the first hours, but a long tail fails much later. Removing 87.8% takes 1,200 use-equivalent hours; removing 99% would take about **1.62×10^4** h, more than thirteen times longer. Burn-in time is expensive in ovens, boards and inventory. Alternatives:
   - reduce the weak population at its source by improving the process;
   - use stronger accelerations, such as voltage stress screens, so that each hour counts for more;
   - screen outliers statistically (part average testing, IDDQ);
   - burn in at wafer level, or adapt burn-in to each lot's measured quality.
3. With a 10 MHz tester error, the guard band for 100 ppm escapes falls from 50.4 to **22.9** MHz, and the overkill falls from 13.1% to **6.1**%. Halving tester error roughly halves both, because both are set mainly by how far measurement noise can carry parts across the limit. Every good part no longer discarded is revenue, so tester accuracy has a direct price.
4. Tighter process control is worth money to the fab's customers, not just to the fab. In Part 4, cutting σ from 0.15 to 0.10 GHz raises the bin revenue from $331.8 to $345.4 per part, **4.1**% more from the same wafers, because fewer parts fall into the low bins. That gives a fab a basis to price tighter distributions, and gives a customer a reason to pay for them or to choose the fab with the better process control. In diligence, ask for the distribution of a key parameter, not just its mean.

</details>

## Optional hardware

None needed. If you have access to a microcontroller board, measure the maximum clock frequency of several boards with a simple timing-loop test; the spread you see is the raw material of speed binning.
