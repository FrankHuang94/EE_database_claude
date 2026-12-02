# Lab 00-04 · Your Toolchain, End to End

**Chapter:** [00-04](../../chapters/00-04-toolchain-walkthrough.md) · **Notebook:** [00-04-toolchain.ipynb](00-04-toolchain.ipynb) · **Time:** about 1 hour (plus installation)

## Objective

Install the tools, prove they work, and learn to read and trust (or distrust) their output.

## Files

| File | Purpose | Checked against |
|---|---|---|
| [divider.cir](divider.cir) | DC operating point of two dividers, one with the "M" typo, plus Problem 00-04.4 | Examples 00-04.1–2, Problem 00-04.4 |
| [rc_ac.cir](rc_ac.cir) | AC sweep of two RC low-pass filters | Example 00-04.5, Problem 00-04.5 |
| [mux2.v](mux2.v), [mux2_tb.v](mux2_tb.v) | A 2:1 multiplexer and its exhaustive self-checking testbench | Example 00-04.4 |
| [00-04-toolchain.ipynb](00-04-toolchain.ipynb) | Floating-point experiments, a Newton–Raphson diode solver, and running the tools from Python | Built-in asserts |

## Procedure

1. Install the toolchain following [SETUP.md](../../../../SETUP.md), then run the smoke tests from the repository root:

   ```bash
   python tools/run_spice.py smoke
   ```

   ```bash
   python tools/run_hdl.py
   ```

2. Run this lab's netlists and testbench. **Predict each result first.**

   ```bash
   python tools/run_spice.py 00-04
   ```

   To see the raw simulator output, run `ngspice -b divider.cir` from this folder.
3. Open the notebook and run all cells. Work through the predict prompts.
4. **Break something on purpose.**
   - Edit [../../chapters/00-04-toolchain-walkthrough.md](../../chapters/00-04-toolchain-walkthrough.md): in the answer key, change the value for `Ex 00-04.1a` from `2.000` to `2.010`.
   - Run `python tools/run_verify.py 00-04` and read the failure message.
   - Then restore the value: run `git checkout -- courses/00-orientation/chapters/00-04-toolchain-walkthrough.md`.

   You have just seen how this repository protects every number.
5. If GTKWave is installed, open `mux2_tb.vcd` (created by the testbench) and look at the eight input combinations.

## Expected results

| Exercise | Expected |
|---|---|
| `divider.cir` | vout = 2 V; isrc = −0.001 A; vtypo = 5 V (the "M" trap); vb4 = 2.5 V |
| `rc_ac.cir` | f3db_1 = 159.2 Hz; f3db_2 = 1.592 kHz; db_10k_2 = −16.07 dB |
| `mux2_tb.v` | "Checked 8 vectors, 0 errors" and TEST PASSED |
| Newton from 0.70 V | converges to $|\Delta V| < 1$ nV in 5 iterations; $V_D = 0.6925$ V |
| Deliberate break (step 4) | the verify script prints `FAIL Ex 00-04.1a computed 2, published 2.010 (±0.0005)` and exits with an error |

<!-- answer-key -->
| ID | Quantity | Value | Unit |
|---|---|---|---|
| Lab 00-04.1 | Newton iterations from 0.70 V to 1 nV | 5 | — |
| Lab 00-04.2 | first Newton iterate from 0.60 V | 1.358 | V |
| Lab 00-04.3 | step size during the crawl back | 25.9 | mV |
| Lab 00-04.4 | Newton iterations from 0.60 V | 32 | — |

## Discussion questions

1. The "M" typo produced a perfectly plausible-looking 5 V. What habits catch errors like this before they reach a design review?
2. Why does Newton–Raphson converge so quickly near the answer, yet badly from 0.60 V? Sketch $g(V)$ and the tangent line at 0.60 V.
3. What is the relationship between an answer key in this repository and a testbench in a chip project?

<details><summary>Answers to the discussion questions</summary>

1. Several layers, each cheap:
   - Write the expected answer, with units and an order of magnitude, *before* simulating.
   - Read every value back from the operating-point printout, not just the node you care about.
   - Adopt naming rules ("meg" for 10⁶, never "M") and lint netlists for suspicious suffixes.
   - Make the check automatic: an `EXPECT` line, an assertion, or a test that compares against an independent hand calculation.
   - Have a second person review the netlist with the schematic.

   A plausible wrong number is the dangerous kind, because nothing looks broken.
2. Near the root, $g(V)$ is almost a straight line, so the tangent lands almost exactly on the zero. The remaining error is set by the curvature and is proportional to the *square* of the previous error. The number of correct digits roughly doubles each step (quadratic convergence), which is why 0.70 V converges in 5 iterations. At 0.60 V the diode carries little current, so $g$ is dominated by the resistor and its slope is shallow. The tangent therefore shoots far to the right: the first iterate is **1.358** V, where the exponential is astronomically large. From there each step only removes about one thermal voltage, **25.9** mV, because $g/g' \approx V_T$ when the exponential dominates. Crawling back to 0.6925 V takes **32** iterations. Your sketch should show a nearly flat tangent at 0.60 V crossing zero far to the right of the root. Circuit simulators limit the step size (Course 10) to avoid exactly this.
3. They are the same idea. The answer key is the *golden reference*: the expected value, computed independently of the thing being checked. The verify script is the *self-checking testbench*: it recomputes each value and fails loudly on a mismatch. Both of these map onto chip practice:
   - **Tolerance:** half a unit in the last digit plays the role of the comparison criterion.
   - **Coverage:** `v.finish()`, which fails if any key entry goes unchecked, plays the role of coverage closure.
   - **Regression:** CI on every push is the nightly regression run.

   The limitation is also shared: a check only catches errors that its independent model does not repeat.

</details>

## Optional hardware version

1. Build the divider of Example 00-04.1 with 3 kΩ and 2 kΩ (use 3.3 kΩ and 2.2 kΩ if those are what you have), and measure $V_{out}$ with a multimeter.
2. Compare with the simulation using your actual measured resistances. Agreement within about 1% is normal for 1% resistors, and this is your first model-to-hardware correlation.
