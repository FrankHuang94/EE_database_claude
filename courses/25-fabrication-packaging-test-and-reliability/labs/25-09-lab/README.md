# Lab 25-09 · Extrapolating Reliability: TDDB Models, Weibull Scaling, HTOL and ESD

**Objective.** Fit three breakdown models to the same stress data and see where they diverge, scale test-capacitor lives to chips and ppm targets, find out what a 60% confidence FIT bound really promises, and simulate an ESD discharge into a pad clamp in ngspice.

**Chapter:** [25-09 · Reliability Physics](../../chapters/25-09-reliability-physics.md)

## Background

§3.3 gave the E, 1/E and power-law TDDB models and the weakest-link scaling $t_F = \eta(A_{chip}/A_{test})^{-1/\beta}(-\ln(1 - F))^{1/\beta}$. §3.6 gave the HTOL bound $\lambda_U = \chi^2_{CL,\,2f+2}/(2NtAF)$. §3.5 gave the HBM clamp equations $I_{pk} = (V_0 - V_h)/(R_{HBM} + R_{on})$ and $V_{pad} = V_h + I_{pk}R_{on}$.

## Files

- `reliability.py`: Arrhenius and Black acceleration, the two-phase EM exponent, the Blech length, TDDB fits, Weibull scaling, BTI extrapolation, the HBM clamp, HTOL FIT bounds with a Monte Carlo check, and sums of mechanisms.
- `hbm_esd.cir`: ngspice netlist of a 2 kV HBM discharge into a 5 V, 1 Ω clamp, with `EXPECT` lines tied to Example 25-09.7.
- `25-09-reliability-lab.ipynb`: the notebook for Parts 1 to 3.

## Procedure

**Part 1 · Diverging models** (notebook). Fit the three models through Example 25-09.4's points, *predict* the field at which the E and power-law extrapolations differ by a factor of 1,000, then find it and plot all three against field.

**Part 2 · Weibull slope** (notebook). *Predict* how the 100 ppm scale factor of Example 25-09.5 changes when β falls from 2 to 1.2, then compute it and plot it against β.

**Part 3 · What 60% means** (notebook). Simulate many zero-failure HTOL runs of TI's test for a product whose true rate equals the 60% bound. *Predict* the pass fraction, then count it.

**Part 4 · ESD in ngspice** (netlist). Run `ngspice -b hbm_esd.cir` and compare its peak current, peak pad voltage and current at one time constant with Example 25-09.7. Then *predict* the peak pad voltage with a 2 Ω clamp, change `Ron`, and rerun.

## Expected results

<!-- answer-key -->

| ID | Quantity | Value | Unit |
|---|---|---|---|
| Lab 25-09.a | field where E and power law differ 1,000-fold | 3.79 | MV/cm |
| Lab 25-09.b | 100 ppm scale factor at beta 1.2 | 1.47e-6 | |
| Lab 25-09.c | zero-failure pass fraction at the bound | 0.40 | |
| Lab 25-09.d | peak pad voltage, 2 ohm clamp | 7.66 | V |
| Lab 25-09.e | 90% bound for 2 FIT at 60%, zero failures | 5.0 | FIT |

The simulated pass fraction (200,000 runs) agrees with $e^{-\chi^2/2}$ = 0.40 within 0.005, and ngspice reproduces Example 25-09.7's peak current, peak pad voltage and current at one time constant within 0.4%.

## Discussion

1. In Part 1, the models agree perfectly at the stress points. What kind of data would discriminate between them, and why is it expensive to collect?
2. Part 2 shows the scale factor is very sensitive to β. What physical property of thin oxides makes β small?
3. Part 3: a vendor quotes 2 FIT "at 60% confidence". What would you ask before using that number in a system reliability budget?
4. Part 4's clamp is linear. Real snapback clamps trigger at a higher voltage before settling to their holding voltage; how would that change the peak pad voltage, and what does CDM's faster edge add?

<details><summary>Answers to the discussion questions</summary>

1. Failure times at fields close to the use condition. The three models agree at the high-field stress points by construction and diverge only far below them, so only low-field data can tell them apart. Such tests are expensive because time to failure grows enormously as the field falls: weeks become years. A useful test also needs many samples at several low fields to pin down the curvature and the low-percentile tail. In practice, engineers combine intermediate-field data with physical understanding of the defect-generation mechanism.
2. Breakdown occurs when randomly generated defects form a conducting path across the oxide (the percolation model). In a thin oxide only a few defects are needed to bridge it, so the point at which the path completes is dominated by the randomness of a handful of defects. The time to breakdown then varies widely from device to device, and a wide distribution means a small Weibull slope. In the percolation model, β is roughly proportional to oxide thickness. Small β makes extrapolation to 100 ppm very sensitive (Part 2), which is why thin-oxide reliability needs large samples.
3. Ask for the raw data: devices, hours, stress temperature and voltage, failures, and the activation energy and voltage acceleration used to convert to use conditions. Also ask how many lots were tested and which failure mechanisms the test actually exercises (HTOL does not cover every wear-out mechanism at use conditions). Then recompute at your own confidence level: with zero failures, 2 FIT at 60% becomes about **5.0** FIT at 90%, a factor of 2.51. A budget built from 60% figures is optimistic by that factor for every part in it.
4. A snapback clamp does nothing until the pad reaches its trigger voltage, so the pad voltage first rises to that trigger level, plus any overshoot while the clamp turns on. Only then does it snap back to the holding voltage plus $I R_{on}$. The peak pad voltage is therefore set by the trigger voltage rather than by the linear clamp's $IR$, and it must stay below the breakdown of whatever the pad protects (usually a thin gate oxide). CDM adds a much faster edge, with sub-nanosecond rise and amperes of peak current. Turn-on delay then matters more, and the voltage across the inductance of the power and ground buses ($L\,di/dt$) adds to the clamp voltage. CDM therefore needs fast-triggering clamps placed close to the pads and to the protected circuits.

</details>

## Optional hardware

None needed. Published failure-analysis images (for example in IRPS proceedings) of electromigration voids and oxide breakdown spots show the physical damage these models describe.
