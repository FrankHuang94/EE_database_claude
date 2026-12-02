# Lab 25-06 · I/O, Escape Routing, Power Bumps and Joint Fatigue

**Objective.** Compute perimeter and area-array I/O, size substrate escape routing and power-bump budgets, map solder-joint strain over a bump array, and find how much the weakest joint shortens a package's fatigue life.

**Chapter:** [25-06 · Packaging I](../../chapters/25-06-packaging-fundamentals.md)

## Background

§3.2 compared perimeter I/O $4D/p_w$ with area-array I/O $(D/p_a)^2$. §3.3 gave the traces between pads, $\lfloor(p - d - s)/(w + s)\rfloor$, and the layers needed to escape $R$ rows. §3.5 derived joint shear strain $\gamma = \Delta\alpha\,\Delta T\,L_{DNP}/h$, Coffin–Manson life $N_f \propto \gamma^{-2}$, and the weakest-link Weibull scale $\eta_{pkg} = (\sum_i \eta_i^{-\beta})^{-1/\beta}$.

## Files

- `package.py`: I/O counts and crossover, escape routing, power bumps, a bump grid, joint strain, and the package's weakest-link life by formula and by Monte Carlo.
- `25-06-package-lab.ipynb`: the notebook for all four parts.

## Procedure

**Part 1 · Escape routing** (notebook). For a 150 µm array with 80 µm pads and 12 µm/12 µm lines, *predict* the layers needed to escape 15 rows, then compute them and sweep the line width.

**Part 2 · Strain map** (notebook). For a 25 mm × 25 mm die on a 150 µm grid, *predict* the fraction of joints whose strain is within 10% of the corner's, then compute it and plot the strain map.

**Part 3 · Weakest link** (notebook). For a 20 mm die on a 150 µm grid (Example 25-06.4's materials and cycle), with Weibull shape 4 and $N_f \propto \gamma^{-2}$, *predict* the package's characteristic life relative to its most-strained joint, then compute it by formula and by Monte Carlo.

**Part 4 · Power bumps** (notebook). *Predict* the power bumps for a 1,500 W die at 0.70 V with 0.2 A per bump, then compute them and sweep the supply voltage.

## Expected results

<!-- answer-key -->

| ID | Quantity | Value | Unit |
|---|---|---|---|
| Lab 25-06.a | escape layers, 80 µm pads, 12/12 µm | 5 | |
| Lab 25-06.b | joints within 10% of corner strain | 2.3 | % |
| Lab 25-06.c | package scale relative to corner joint | 0.178 | |
| Lab 25-06.c1 | equivalent number of corner joints | 990 | |
| Lab 25-06.d | power bumps, 1,500 W | 1.07e4 | |
| Lab 25-06.e | power bumps at 0.60 V | 1.25e4 | |
| Lab 25-06.f | delivery-path resistance for a 5% drop at 0.70 V | 16.3 | µΩ |
| Lab 25-06.g | delivery-path resistance for a 5% drop at 0.60 V | 12.0 | µΩ |
| Lab 25-06.h | weight of a joint at 80 % of corner strain | 0.17 | |

The Monte Carlo mean first-failure life agrees with the Weibull formula's mean, $\eta_{pkg}\Gamma(1 + 1/\beta)$, within 2%.

## Discussion

1. Only a few percent of the joints are near the corner strain (2.3% for Part 2's 25 mm die), yet Part 3's 20 mm package behaves like about 990 corner joints. Where does the rest of the weakest-link penalty come from?
2. How would underfill change Part 3's answer if it cut every joint's strain by the same factor? If it cut corner strain more than centre strain?
3. Why do substrate makers quote line and space so prominently?
4. Lowering the core supply raises the current for the same power. What does that do to the bump budget, and what does that imply for low-voltage AI chips?

<details><summary>Answers to the discussion questions</summary>

1. From the many joints that are not at the corner but are not far from it either. With Weibull shape 4 and life proportional to $\gamma^{-2}$, each joint's contribution to the package failure rate scales as $\gamma^{8}$. A joint at 80% of the corner strain still counts as $0.8^8$ = **0.17** of a corner joint. The number of joints at a given distance from the die centre grows with that distance, because the outer rings are longer, so the large population just inside the corner region adds up. That gives about 990 corner-equivalent joints, and $990^{-1/4} = 0.178$, Part 3's package scale.
2. If underfill cut every joint's strain by the same factor $f$, every life would scale by $f^{-2}$. The package's life would scale by exactly the same factor, and the equivalent number of corner joints would not change: a factor of 3 in strain is a factor of 9 in life. If it cut corner strain *more* than centre strain, the strain map would become flatter. More joints would sit near the new maximum, so the equivalent count would rise, and the package would gain less than its corner joint did. Underfill's real benefit lies between these cases, and must be checked with the full map.
3. Line and space set how many traces fit between pads and vias, which sets how many layers it takes to escape a bump array (Part 1: 5 layers at 12/12 µm for 15 rows). Layer count drives substrate cost, yield and lead time, and finer lines also allow more die-to-die wires per millimetre of edge. For a substrate maker, line and space is the headline capability, much as the node is for a wafer fab, and it is what customers compare first.
4. Current is $P/V$, so the bump count rises as $1/V$: 1,500 W at 0.70 V needs about 1.07×10⁴ power bumps at 0.2 A each, and at 0.60 V it needs **1.25×10^4**. Worse, the allowed IR drop is a fixed *fraction* of a smaller voltage while the current grows. For a 5% drop budget, the permitted resistance of the whole delivery path falls from **16.3** µΩ at 0.70 V to **12.0** µΩ at 0.60 V, scaling as $V^2/P$. Low-voltage AI chips therefore push power delivery to its limits. That is why the industry is moving to backside power networks, voltage regulators inside the package or under the die, and higher distribution voltages that are converted down as close to the die as possible (22-10).

</details>

## Optional hardware

None needed. Cross-sections of a failed BGA package (often available from failure-analysis labs or in published teardowns) show the crack paths at corner joints predicted here.
