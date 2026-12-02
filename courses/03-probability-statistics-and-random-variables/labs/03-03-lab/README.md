# Lab 03-03 · Expectation, Variance and Functions of Random Variables

**Chapter:** [03-03](../../chapters/03-03-expectation-and-functions-of-rvs.md) · **Notebook:** [03-03-expectation.ipynb](03-03-expectation.ipynb) · **Time:** about 75 minutes

## Objective

1. Watch sample averages converge to expectations, at the rate $\sigma/\sqrt n$.
2. Confirm that linearity of expectation survives clustered defects while the spread does not.
3. Check the power decomposition (total = DC + AC) on a converter current and a random-phase sinusoid.
4. Compare sampled functions of random variables (squared Gaussian, log-normal) with the change-of-variables densities.
5. See how loose Chebyshev's inequality is, and which distribution makes it tight.
6. Measure the PAPR of OFDM and DFT-spread OFDM against the complex-Gaussian prediction.
7. Find the best loading factor for an 8-bit ADC with a Gaussian input.

## Background

Chapter sections 3.1–3.9 and Examples 03-03.1 to 03-03.7. As in Labs 03-01 and 03-02, the "hardware" is a seeded random-number generator (seed 2026), so the printed numbers match the ones quoted below.

## Procedure

1. Run all notebook cells in order, writing a prediction before each **🔮 Predict** cell.
2. **Part 2:** predict whether clustering changes the mean, the standard deviation, or both.
3. **Part 4:** predict the fraction of noise-power samples above 4 times the average, and the mean-to-median ratio of the leakage.
4. **Part 5:** predict which distribution comes closest to the Chebyshev bound.
5. **Part 6:** predict the OFDM PAPR at $10^{-4}$ and the improvement from DFT spreading.
6. **Part 7:** predict the best loading factor for 8 bits.

## Expected results

| Part | Quantity | Expected |
|---|---|---|
| 1 | retransmissions | theory $\mathbb{E}[K] = 1.1275$, σ = 0.3791; the seeded 200,000-packet run gives 1.1267 and 0.3779 |
| 2 | good dies per wafer | mean 540 in both models (seeded 539.99 and 540.04); standard deviation 7.141 in theory for independent dies (seeded 7.118) but 47.17 with clustering (seeded 47.11), by the law of total variance of 03-04 §3.5 |
| 3 | inductor current | variance 0.75 A², RMS 10.04 A; random-phase sinusoid of amplitude 2: mean square 2 |
| 4 | functions | $P(X^2 > 4) = 2Q(2) = 0.04550$ (seeded 0.04558); standard deviation over mean of $X^2$: 1.414; log-normal mean over median 1.269 (seeded 1.2704) |
| 5 | Chebyshev | at ±3σ: uniform 0, Gaussian about 0.0027, Laplace about 0.014, three-point 0.1111, which equals the bound $1/9$ |
| 6 | PAPR | OFDM at $10^{-4}$: seeded 9.60 dB against the complex-Gaussian 9.643 dB; DFT-spread OFDM about 3 dB lower (seeded 6.67 dB) |
| 7 | ADC loading | optimum $k = 3.924$, SNR 40.60 dB; measured SNRs within about 0.3 dB of the formula; at $k = 3$ about 33.4 dB |
| Your turn 1 | 12-bit loading | optimum $k = 5.013$, 62.71 dB; at the 8-bit optimum $k = 3.924$ only 50.43 dB, a loss of 12.29 dB |

<!-- answer-key -->
| ID | Quantity | Value | Unit |
|---|---|---|---|
| Lab 03-03.a | mean transmissions | 1.1275 | — |
| Lab 03-03.b | expected good dies per wafer | 540 | — |
| Lab 03-03.c | standard deviation, independent dies | 7.141 | — |
| Lab 03-03.d | RMS inductor current | 10.04 | A |
| Lab 03-03.e | P(X² > 4) | 0.04550 | — |
| Lab 03-03.f | log-normal mean over median | 1.269 | — |
| Lab 03-03.g | Chebyshev bound at ±3σ | 0.1111 | — |
| Lab 03-03.h | complex Gaussian PAPR at 1e-4 | 9.643 | dB |
| Lab 03-03.i | optimum loading, 8 bits | 3.924 | — |
| Lab 03-03.j | optimum SNR, 8 bits | 40.60 | dB |
| Lab 03-03.k | formula SNR at k = 3, 8 bits | 33.44 | dB |
| Lab 03-03.l | Laplace tail beyond ±3 at unit variance | 0.01437 | — |
| Lab 03-03.m | standard deviation with clustering | 47.17 | — |
| Lab 03-03.n | 12-bit SNR at k = 3.924 | 50.43 | dB |
| Lab 03-03.o | loss against the 12-bit optimum | 12.29 | dB |
| Lab 03-03.p | class-B efficiency gain for 3 dB lower PAPR | 1.41 | — |
| Lab 03-03.q | average efficiency with 3 dB lower PAPR | 41.2 | % |
| Lab 03-03.r | 8-bit SNR at k = 10 | 32.94 | dB |
| Lab 03-03.s | 8-bit loss against the optimum at k = 10 | 7.66 | dB |
| Lab 03-03.t | 12-bit SNR at k = 10 | 57.02 | dB |
| Lab 03-03.u | 12-bit loss against the optimum at k = 10 | 5.70 | dB |

## Discussion questions

1. In Part 2 the clustered model's standard deviation is more than six times the independent one, with the same mean. A fab reports an average yield of 90% and plans capacity from it. What else should a buyer of wafers ask for, and why?
2. Part 6 shows DFT spreading lowering PAPR by about 3 dB. In the ideal class-B model of Example 03-03.7, what is that worth in average efficiency? Why might a base station still prefer OFDM in the downlink?
3. A product manager proposes setting an ADC's full scale "with 20 dB of headroom above the RMS signal" for a noise-like input. Translate that into a loading factor, and use Part 7 to judge it for 8 and 12 bits.

<details><summary>Answers to the discussion questions</summary>

1. The mean says nothing about the spread, and the spread drives capacity planning. Ask for:
   - the wafer-to-wafer and lot-to-lot distribution of yield (standard deviation, percentiles, the worst lots of the last year);
   - wafer maps showing edge and spatial clustering;
   - yield by die size, since large dies suffer more from clusters;
   - the trend over time and how often excursions happen.

   With clustering, the number of good dies per wafer varies more than six times as much as the independent model predicts (47.17 against 7.141). Planning to the mean leaves you short whenever a bad lot arrives. Plan to a low percentile instead, hold a die bank, and write yield terms (or price adjustments) into the supply contract.
2. In the ideal class-B model, $\bar\eta \propto 1/\sqrt{x}$, where $x$ is the peak-to-average power ratio used to set $a_{\max}$. A PAPR 3 dB lower multiplies the average efficiency by $10^{3/20}$ = **1.41**, from 29.20% to about **41.2**% (treating the envelope's shape as unchanged, which is only roughly true for DFT-spread signals). That is why phone uplinks use DFT-spread OFDM: the handset's battery life and heat depend on PA efficiency. A base station can still prefer OFDM in the downlink. It has a larger power and cooling budget, it can afford crest-factor reduction and digital predistortion, and OFDM lets it schedule many users flexibly in frequency and combine with MIMO, while keeping the phone's receiver simple.
3. Twenty decibels of headroom puts full scale at 10 times the RMS value, a loading factor $k = 10$. That is far above the optimum. For 8 bits the formula of Part 7 gives **32.94** dB, **7.66** dB below the optimum of 40.60 dB at $k = 3.924$, which wastes more than a bit of resolution. For 12 bits it gives **57.02** dB, **5.70** dB below the optimum of 62.71 dB. The rule "plenty of headroom" sounds safe, but for a noise-like signal it trades a vanishingly rare clip for a large, permanent loss of SNR. Set the loading near the optimum for the resolution, and leave headroom only for genuine uncertainty in the signal level, such as gain variation or slow fading.

</details>

## Optional hardware version

With any signal generator that can produce an OFDM or noise waveform, and a spectrum analyzer or oscilloscope with a CCDF or statistics function (most modern instruments have one), measure the CCDF of the signal's power. Compare the PAPR at $10^{-2}$ and $10^{-4}$ with the complex-Gaussian predictions of 6.63 dB and 9.64 dB, then capture for ten times longer and watch the reported "peak" or crest factor rise while the CCDF at a fixed probability stays put.
