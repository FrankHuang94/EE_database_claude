# Lab 25-10 · Qualification Equivalence and FMEDA Metrics

**Objective.** Convert qualification stresses into field equivalents, compute FMEDA hardware metrics and find the safety-mechanism coverage they demand, and check the dual-point PMHF approximation against a Monte Carlo of latent faults and periodic self-test.

**Chapter:** [25-10 · Qualification and Functional Safety](../../chapters/25-10-qualification-and-functional-safety.md)

## Background

§3.2 gave the Coffin–Manson cycling equivalence $(\Delta T_s/\Delta T_{field})^n$ and the mission-profile stress hours $\sum w_it_{life}/AF(T_i \to T_s)$. §3.4 defined SPFM and LFM and derived the dual-point rate $\lambda_L\lambda_{DD}\tau$, with $\lambda_{DD}$ the covered dangerous-fault rate and $\tau$ half the test interval. §3.6 gave the vehicle defect fraction $1 - (1 - p)^M$.

## Files

- `qual.py`: temperature-cycling and HTOL equivalence, FMEDA metrics, the dual-point rate, a Monte Carlo of latent faults with periodic test, vehicle defect fractions and zero-failure sample sizes.
- `25-10-qual-lab.ipynb`: the notebook for all four parts.

## Procedure

**Part 1 · Coverage requirement** (notebook). For Example 25-10.4's element, *predict* the lockstep diagnostic coverage needed for a 99% SPFM, then solve for it and plot SPFM and LFM against the coverages.

**Part 2 · Activation energy** (notebook). *Predict* the stress hours at 150 °C that cover the automotive mission profile with $E_a$ = 0.5 eV, then compute them and plot against $E_a$.

**Part 3 · Latent faults by Monte Carlo** (notebook). With a latent-fault rate of 2 × 10⁻⁶/h, a covered dangerous-fault rate of 2 × 10⁻⁵/h (both scaled up so effects are visible), a 15,000 h life and a self-test every 1,000 h, *predict* how close the simulated dual-point rate comes to $\lambda_L\lambda_{DD} T/2$, then simulate it.

**Part 4 · Vehicles** (notebook). *Predict* the fraction of vehicles with 20,000 components at 0.1 ppm that carry a defect, then compute it and plot against the component rate.

## Expected results

<!-- answer-key -->

| ID | Quantity | Value | Unit |
|---|---|---|---|
| Lab 25-10.a | lockstep coverage for 99% SPFM | 98.2 | % |
| Lab 25-10.b | stress hours at 150 °C, 0.5 eV | 2.33e3 | h |
| Lab 25-10.c | simulated over approximate dual-point rate | 0.98 | |
| Lab 25-10.d | vehicles affected | 0.200 | % |
| Lab 25-10.e | coverage needed for 99% SPFM with no safe faults | 98.9 | % |
| Lab 25-10.f | share of the mission covered at 0.5 eV by a 0.7 eV test | 55.1 | % |

The simulated ratio falls slightly below 1 for two reasons, both second order in the rates: a latent fault can only arrive while none has arrived before (the survival factor $e^{-\lambda_Lt}$ is not quite 1 here), and the chance of a dangerous fault during an exposure $w$ is $1 - e^{-\lambda_{DD}w}$, a little less than $\lambda_{DD}w$. The first effect is the larger. With real FIT-level rates the approximation is essentially exact.

## Discussion

1. Part 1 shows SPFM depends on the safe-fault fraction as well as on coverage. Why do FMEDA reviews scrutinize the safe-fault assumptions so closely?
2. In Part 3, what happens to the ratio as the test interval approaches the vehicle life? Why?
3. Part 2: a supplier qualifies with $E_a$ = 0.7 eV, but the dominant field mechanism has 0.5 eV. What is the consequence?
4. Part 4: which is easier to improve, the component count or the per-component defect rate, and who controls each?

<details><summary>Answers to the discussion questions</summary>

1. Safe faults are removed from the dangerous total before coverage is applied, so every FIT declared "safe" improves SPFM without any diagnostic hardware. In Example 25-10.4, the 80 FIT of safe faults lower the coverage needed for a 99% SPFM from **98.9**% (if none were safe) to 98.2%. Safe-fault fractions are often engineering judgements rather than measurements. They are the easiest number to make optimistic, so reviewers ask how each was justified: fault injection, analysis showing the fault cannot violate the safety goal, or conservative defaults.
2. The ratio falls further below 1. The simple estimate $\lambda_L\lambda_{DD}T/2$ assumes both rates are small over the exposure window. Its two neglected terms, the survival factor $e^{-\lambda_Lt}$ and the saturation $1 - e^{-\lambda_{DD}w}$, are both second order in the rates times the window, and the window grows from about 500 h on average with a 1,000 h test interval toward half the vehicle life when the test interval approaches the life. The first-order formula then overstates the dual-point rate by more. With realistic FIT-level rates, the approximation stays good, but the dual-point rate itself grows in proportion to the interval, which is why periodic self-tests matter.
3. The qualification is too short for the real mechanism. A higher activation energy credits each stress hour with more acceleration, so 0.7 eV gives 1,286 stress hours while the 0.5 eV mechanism needs 2,333 h to cover the same mission. The test exercises only **55.1**% of the mission for the mechanism that actually limits field life. Ask the supplier to justify 0.7 eV for that mechanism, or to extend the stress (or raise the temperature) to cover 0.5 eV.
4. The per-component defect rate is the more direct lever. Each supplier controls it through screening, test coverage, burn-in, outlier screens (part average testing) and process control, and improvements apply to every vehicle at once. The component count is set by the vehicle architecture, which the carmaker and its Tier-1 suppliers control. It changes slowly (zonal architectures consolidate ECUs), and features keep adding components. Consolidation also helps less than it seems, because a larger, more integrated chip has a higher defect rate per part. In practice, both are pursued; the zero-defect programs of the automotive supply chain focus on the per-component rate.

</details>

## Optional hardware

None needed. Automotive MCU vendors publish safety manuals and FMEDA summaries for their devices; reading one alongside this lab shows the structure of a real FMEDA.
