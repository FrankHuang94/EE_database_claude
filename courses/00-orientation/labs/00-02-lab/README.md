# Lab 00-02 · Where Abstractions Hold and Where They Leak

**Chapter:** [00-02](../../chapters/00-02-the-abstraction-stack.md) · **Notebook:** [00-02-abstractions.ipynb](00-02-abstractions.ipynb) · **Netlist:** [tline_reflections.cir](tline_reflections.cir) · **Time:** about 45 minutes

## Objective

1. Build intuition for when wires can be treated as lumped.
2. See digital regeneration beat analog noise accumulation, in a Monte Carlo simulation of a million bits.
3. Watch the lumped abstraction fail on a transmission line, in both Python and ngspice.

## Background

Chapter sections 3.2–3.4 and Example 00-02.5 cover the background:

- **Lumped test:** a circuit is lumped if its size is less than λ/10, where $\lambda = v/f$.
- **Digital error probability:** a decision threshold a distance $d$ from the signal, with noise σ, gives error probability $p = Q(d/\sigma)$ per stage.
- **Transmission lines:** a wave reflects at each end with $\Gamma = (R - Z_0)/(R + Z_0)$.

## Procedure

1. Open the notebook and run all cells.
2. **Part 1:** use the `lumped(size, freq, v)` helper to classify five structures of your own choosing, for example a phone's internal antenna feed, a USB cable and a chip package trace.
3. **Part 2:** before running the regeneration cell with `sigma = 0.2`, predict the per-stage digital error rate and how many of 1,000,000 bits will be wrong at least once in 10 stages (an error at one stage is regenerated, possibly wrongly, by the next). Run it and compare.
4. **Part 3:**
   - From the repository root, run `python tools/run_spice.py 00-02` and confirm that the netlist reproduces Example 00-02.5 and Problem 00-02.10.
   - Then change `RS1` in the netlist to `50` and predict the far-end waveform before running it. (Hint: what is $\Gamma_s$?)

## Expected results

| Exercise | Expected |
|---|---|
| Part 2, σ = 0.2 V: per-stage error probability | $Q(2.5) = 6.21\times10^{-3}$ |
| Part 2, σ = 0.2 V: probability of at least one error in 10 stages | 6.04%, about 60,400 of 1,000,000 bits (± about 240 from sampling) |
| Part 3, $R_s = 50\ \Omega$ | $\Gamma_s = 0$: the far end steps cleanly from 0 to 1 V at t = 1 ns, with no ringing (source termination) |

<!-- answer-key -->
| ID | Quantity | Value | Unit |
|---|---|---|---|
| Lab 00-02.1 | per-stage error probability, σ = 0.2 V | 6.21×10^-3 | — |
| Lab 00-02.2 | error probability over 10 stages | 6.04 | % |
| Lab 00-02.3 | far-end peak, 50 ns edge, from echo timing | 1.016 | V |
| Lab 00-02.4 | overshoot, 500 ns edge | 0.16 | % |
| Lab 00-02.5 | wavelength at 5 GHz, velocity 0.7c | 4.20 | cm |
| Lab 00-02.6 | lumped limit, a tenth of a wavelength | 4.20 | mm |

## Discussion questions

1. Why does the analog histogram (Part 2) widen as $\sqrt{N}$ rather than $N$?
2. In Part 3, the slow-edge waveform overshoots by about 1.6%. Where does that small overshoot come from, given that the edge is 25 times longer than the round trip?
3. Name one product you use daily whose design must treat some wires as transmission lines, and estimate the relevant frequency.

<details><summary>Answers to the discussion questions</summary>

1. Each stage adds *independent* noise, and the variances of independent noises add: after $N$ stages the variance is $N\sigma^2$, so the standard deviation is $\sigma\sqrt N$. Independent errors partly cancel, because some stages push up while others push down. Only a *correlated* error, such as the same offset at every stage, grows as $N$. That distinction matters later in noise budgets (Course 17) and in timing jitter: random terms add in quadrature, systematic terms add linearly.
2. The line is still a line, even with a slow edge. Its distributed inductance and capacitance store energy, and both ends reflect: the open far end with $\Gamma_L = +1$ and the 10 Ω source with $\Gamma_s = (10 - 50)/(10 + 50) = -2/3$. Together they make an underdamped, lumped-looking LC circuit. The echoes in the lattice sum arrive $2T_D$ apart with alternating signs, so while the source is ramping each echo lags the one before by a round trip. When the ramp stops, the sum has overshot by

$$
\frac{2T_D}{t_r}\left|\sum_k k\,2\tau_s\Gamma_s^k\right| = \frac{2T_D}{t_r}\,\frac{2\tau_s\lvert\Gamma_s\rvert}{(1 - \Gamma_s)^2} = \frac{2}{50}\times 0.4,
$$

   giving a peak of **1.016** V, as simulated. The overshoot scales as round trip ÷ edge time: a 500 ns edge would overshoot by only **0.16**%. The lumped abstraction is never exact; it becomes an excellent approximation as the edge slows.
3. Any phone or laptop with a USB 3 port qualifies. At 10 Gb/s (USB 3.2 Gen 2) the bit stream's fundamental is half the bit rate, 5 GHz. In a cable with a signal velocity of about $0.7c$ (an assumption typical of cable dielectrics), the wavelength is **4.20** cm, so anything longer than about **4.20** mm, a tenth of a wavelength, is a transmission line. That includes the cable, the connector and the board traces to the controller, which is why USB 3 channels are specified by impedance and loss rather than by resistance.

</details>

## Optional hardware version

With a function generator, an oscilloscope and a few meters of 50 Ω coaxial cable (about 5 ns per meter), you can see real reflections:

1. Drive the cable through the generator's 50 Ω output with a fast square wave.
2. Probe the generator end, then leave the far end open.
3. You should see a step, a plateau lasting one round trip, then a second step as the reflection returns. That staircase is time-domain reflectometry in its simplest form ([13-07](../../../13-electromagnetics/chapters/13-07-transmission-lines-time-domain.md)).
