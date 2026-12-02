# Lab 25-12 · Shmoo Plots, Bug Discovery and Fix Decisions

**Objective.** Generate and fit a synthetic shmoo plot, find minimum voltages, fit a bug-discovery curve, size trace buffers, and compare fix options with a decision tree.

**Chapter:** [25-12 · Post-Silicon Validation and Bring-Up](../../chapters/25-12-post-silicon-validation.md)

## Background

§3.2 gave the trace-buffer storage $SD$ and window $D/f$. §3.3 modelled the shmoo boundary with $F_{max}(V) = K(V - V_{TH})^{\alpha}/V$. §3.4 introduced the Goel–Okumoto curve $m(t) = a(1 - e^{-bt})$, and §3.5 the fix decision tree. §3.6 used the Wilson score interval.

## Files

- `postsi.py`: trace sizing, the alpha-power model and a synthetic shmoo with a least-squares boundary fit, Vmin, Goel–Okumoto fitting, the fix decision tree, Wilson intervals and characterization sample sizes.
- `25-12-postsi-lab.ipynb`: the notebook for all four parts.

## Procedure

**Part 1 · Trace window** (notebook). *Predict* the storage needed to trace 256 signals over 50 µs at 2 GHz, then compute it.

**Part 2 · Shmoo** (notebook). Generate a synthetic shmoo from Example 25-12.2's model with 30 MHz of measurement noise, *predict* how close a least-squares fit of the boundary comes to the true $K$, then fit it and find $V_{min}$ for 2.0 GHz.

**Part 3 · Bug discovery** (notebook). Generate a noisy weekly bug log from $a$ = 120 and $b$ = 0.173 per week, *predict* the fitted total, then fit it by least squares and plot the curve.

**Part 4 · Decisions and statistics** (notebook). *Predict* the break-even success probability of the metal ECO with delay at $2 M a week, then compute it, and compute the Wilson interval for 16 of 320.

## Expected results

<!-- answer-key -->

| ID | Quantity | Value | Unit |
|---|---|---|---|
| Lab 25-12.a | trace storage for 50 µs | 3.05 | MiB |
| Lab 25-12.b | Vmin for 2.0 GHz | 0.565 | V |
| Lab 25-12.c | break-even probability at $2 M/week | 0.338 | |
| Lab 25-12.d | Wilson upper bound, 16 of 320 | 8.0 | % |
| Lab 25-12.e | share of the total found in six weeks | 64.6 | % |

The shmoo fit recovers $K$ within 2%, and the least-squares bug-discovery fit recovers the total within about 10% for the noise used.

## Discussion

1. Part 2: the boundary fit uses the highest passing point per voltage. Why does measurement noise bias it, and in which direction?
2. Part 3: how does the fitted total change if you use only the first six weeks of data? What does that say about early "we're nearly done" claims?
3. Part 4: which input to the decision tree is hardest to estimate in practice, and how would you bound it?
4. How would you design a trace buffer's signal selection before tape-out, knowing you cannot change it afterwards?

<details><summary>Answers to the discussion questions</summary>

1. At each voltage, the boundary point is the highest frequency that passed. With noise, a point slightly above the true boundary sometimes passes by luck, and taking the maximum picks out exactly those lucky passes. That is an extreme-value bias: the fitted boundary sits *above* the true one, so the fit is optimistic, overstating Fmax and understating Vmin. Repeating each point and fitting the 50% (or the required) pass probability removes most of the bias. So does requiring several consecutive passes before counting a point as passing.
2. With $b$ = 0.173 per week, six weeks find only **64.6**% of the total, and the cumulative curve has barely started to bend. The data cannot separate a large total found slowly from a smaller total found fast, so $a$ and $b$ trade off, and the fitted total is very uncertain; noise can push it either way by a large amount. An early "we're nearly done" claim based on a fitted total is not credible until the weekly discovery rate has visibly fallen. Ask for the rate per week of test effort, not the cumulative count, and check that test effort itself has not simply dropped.
3. The probability that the metal ECO actually fixes the bug, without creating a new one. It depends on how certain the root cause is and whether spare cells can implement the fix, and history is sparse. Bound it with evidence: a focused-ion-beam edit on existing silicon that demonstrates the fix, simulation or emulation of the ECO netlist, and the team's past ECO success rate. Then compare the plausible range with the break-even of 0.338: if even the pessimistic end is above it, the decision does not depend on the estimate.
4. Choose signals for *restorability*: state and control signals from which many others can be reconstructed by simulation, rather than wide data buses. Cover the risky places:
   - interfaces between blocks from different teams or vendors;
   - clock- and reset-domain crossings and power-state transitions;
   - new or complex state machines;
   - FIFOs and handshakes;
   - interrupt and exception paths.

   Then add flexibility, because the selection cannot change after tape-out: multiplexers that select among several signal groups, programmable triggers and filters, timestamps, cross-triggering between blocks, and compression. Finally, check the selection against known bug scenarios from past chips, and keep scan dumps as a fallback.

</details>

## Optional hardware

Any microcontroller board with a debugger shows bring-up in miniature: connect through the debug port, halt the core, read registers and memory, and set a hardware breakpoint, the same capabilities a large SoC's debug infrastructure provides at scale.
