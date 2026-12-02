# Lab 25-04 · Dies, Defects and Dollars

**Objective.** Count dies exactly and compare with the formula; simulate random and clustered defects and compare with the yield models; find how cost per good silicon grows with die area; and see how learning speed moves the yield schedule.

**Chapter:** [25-04 · Yield Models and Die Cost](../../chapters/25-04-yield-and-die-cost.md)

## Background

§3.1 gave the dies-per-wafer estimate $\pi d^2/(4A) - \pi d/\sqrt{2A}$. §3.2–3.3 derived the Poisson yield $e^{-AD_0}$ and, by letting the defect density vary as a gamma distribution, the negative-binomial yield $(1 + AD_0/\alpha)^{-\alpha}$. §3.4 defined cost per good die, and §3.5 modelled defect density falling exponentially toward a floor.

## Files

- `yieldcost.py`: the formula and an exact die count over grid offsets, the three yield models, a Monte Carlo of defects per die (uniform or gamma-mixed density), cost per good die and per good mm², harvesting, and the month a yield target is reached.
- `25-04-yieldcost-lab.ipynb`: the notebook for all four parts.

## Procedure

**Part 1 · Counting dies** (notebook). For 10.1 mm die pitch on a 294 mm usable diameter (Example 25-04.1), *predict* whether an optimized grid beats the formula's 601, then search grid offsets and plot the best layout.

**Part 2 · Clustering** (notebook). For 1 cm² dies at an average 1 cm⁻², *predict* the yield with uniform defects and with gamma-clustered defects ($\alpha$ = 3), then simulate 2,000 wafers of 600 dies each and compare with the formulas.

**Part 3 · Cost against area** (notebook). On a \$20,000 wafer with $D_0$ = 0.1 cm⁻² and $\alpha$ = 3, *predict* the die area at which cost per good mm² is twice that of a 50 mm² die, then sweep the area.

**Part 4 · Learning** (notebook). *Predict* when Example 25-04.4's 1 cm² die reaches 80% yield if the learning time constant halves to 3 months, then compute it and plot both learning curves.

## Expected results

<!-- answer-key -->

| ID | Quantity | Value | Unit |
|---|---|---|---|
| Lab 25-04.a | exact dies per wafer, 10.1 mm pitch | 612 | |
| Lab 25-04.b | clustered yield, alpha = 3, AD0 = 1 | 0.422 | |
| Lab 25-04.b1 | uniform (Poisson) yield, AD0 = 1 | 0.368 | |
| Lab 25-04.c | area at which cost per good mm² doubles | 602 | mm² |
| Lab 25-04.d | month for 80% with tau = 3 months | 3.1 | months |
| Lab 25-04.e | gain of the optimized grid over the formula | 1.9 | % |

The simulated yields fall within 1% of the formulas.

## Discussion

1. Why does an optimized grid beat the formula, and by more for some die sizes than others?
2. In Part 2 the clustered simulation has the same average defect count per die as the uniform one. Where do its "extra" defects go?
3. Beyond about 600 mm², every square millimetre costs twice as much as at 50 mm². How does that shape the choice between a monolithic die and chiplets?
4. What could a fab do to halve its learning time constant, and what would it cost?

<details><summary>Answers to the discussion questions</summary>

1. The formula is an average: area ratio minus an edge-loss term proportional to the circumference over the die size. A real grid can be shifted to fit the circle better than the average shift does, so a search over offsets finds more whole dies (612 against the formula's 601 here, **1.9**% more). How much better depends on how the die pitch "quantizes" against the diameter: for some sizes the rows and columns happen to fit the circle well, for others a whole row just misses. The gain jumps around with die size and is larger, relative to the count, for large dies.
2. They are concentrated on dies that already have defects, and on some wafers more than others. A cluster puts two, three or more defects on one die, and every defect beyond the first is wasted on a die that was already dead. With the same average count, fewer dies are hit at least once, so the yield is higher: 0.422 against 0.368 for uniform defects.
3. Splitting a large design into chiplets makes each die small enough to sit on the flat part of the cost-per-good-mm² curve, and known-good-die testing keeps bad chiplets out of packages. But chiplets add die-to-die interfaces (area, power, latency), advanced packaging and its own assembly yield, and extra test. Monolithic stays attractive on a mature node with low $D_0$, or for designs that cannot tolerate the interface penalty. Chiplets win on a new node with high $D_0$, for designs near the reticle limit, and where the chiplets can be reused across products (25-07 models the full trade).
4. Shorten each learning cycle: run more wafers early to accumulate defect data faster, use short-loop test structures (SRAM arrays, via chains) that report in days rather than months, add inline inspection and metrology, speed up failure analysis, and apply yield analytics. Every one costs money: inspection tools, engineering wafers that are never sold, engineering staff, and "hot lot" priority that slows the rest of the fab. The payback is the area between the two learning curves: Part 4's 80% point arrives at 3.1 months instead of later, and every month at higher yield is margin on every wafer.

</details>

## Optional hardware

None needed.
