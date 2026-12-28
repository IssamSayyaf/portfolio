---
title: The halfband polyphase filter, explained from scratch
date: 2026-12-28
tags: [dsp, filters, fir, halfband, polyphase, python]
excerpt: A halfband FIR filter has almost half of its taps equal to exactly zero, and one of its two polyphase branches is only a delay. Two of them take 48 kHz to 12 kHz with 10.5 multiplications per input sample, compared here with the Kaiser polyphase FIR and CIC4.
draft: false
---

So far in this series, the [polyphase Kaiser FIR](post.html?p=polyphase-fir-explained) was precise
but needed 46.75 multiplications per input sample, and the
[CIC filter](post.html?p=cic-filter-explained) needed none but was not precise enough.

The **halfband filter** sits between them. It is a normal FIR filter with one special property:
almost half of its taps are **exactly zero**, so there is nothing to compute for them. The price
is that it can only downsample by 2. For a factor of 4, we use two in a row:

$$
48 \text{ kHz} \;\rightarrow\; \text{Halfband 1} \;\rightarrow\; \downarrow 2 \;\rightarrow\;
24 \text{ kHz} \;\rightarrow\; \text{Halfband 2} \;\rightarrow\; \downarrow 2 \;\rightarrow\;
12 \text{ kHz}
$$

| Item | Value |
| --- | --- |
| Input sample rate | 48,000 Hz |
| Total downsampling factor | 4, as 2 × 2 |
| Output sample rate | 12,000 Hz |
| Passband edge | 5,000 Hz |
| Largest passband error | 0.001 |
| Alias rejection over 0–5 kHz | 60 dB |

```{important} One requirement is different from the first post
The first post asked for 60 dB from **6 kHz**. A halfband filter cannot do that, and section 3
shows why. Here we ask that nothing folds onto the **0–5 kHz band** above −60 dB, so the last
stopband starts at **7 kHz**. To stay fair, the comparison includes a Kaiser filter designed for
this easier requirement too.
```

## 1. Where the zeros come from

A windowed low-pass filter is a sinc multiplied by a window. Let $f_s$ be the sample rate of the
stage and $f_c$ its cutoff. Now choose the cutoff at exactly one quarter of the sample rate:

$$f_c = \frac{f_s}{4} \quad\Rightarrow\quad \frac{2f_c}{f_s} = \frac{1}{2}$$

With $d = n - N/2$, the distance from the centre tap, the ideal response becomes

$$h_{\text{ideal}}[d] = \frac{1}{2}\operatorname{sinc}\!\left(\frac{d}{2}\right)$$

A sinc is zero at every integer except 0. So $\operatorname{sinc}(d/2)$ is zero whenever $d$ is
even, except at the centre:

| Distance $d$ | 0 | 1 | 2 | 3 | 4 | 5 |
| --- | --- | --- | --- | --- | --- | --- |
| Tap value | 0.5 | 0.3183 | **0** | −0.1061 | **0** | 0.0637 |

Multiplying by a window changes the other values, but zero stays zero.

![Taps of a halfband filter](images/halfband/fig01_taps.svg "Top: with this cutoff, the sinc crosses zero at every second sample. Bottom: after the window, 24 of the 51 taps are zero and the centre tap is 0.5.")

## 2. The symmetry behind it

The same property can be seen in frequency. Remove the delay of the filter and call its real-valued
gain $G(f)$. For a halfband filter:

$$G(f) + G\!\left(\frac{f_s}{2} - f\right) = 1$$

What the filter keeps at one frequency, it removes at the mirror frequency.

![Halfband symmetry](images/halfband/fig02_symmetry.svg "The second stage, at 24 kHz. The two white points are mirror images around 6 kHz: 0.907 + 0.093 = 1.")

Two things follow:

- **The band edges are linked.** If the passband ends at $f_{\text{pass}}$, the stopband begins at
  $f_s/2 - f_{\text{pass}}$. You choose one, and the other is fixed.
- **The errors are linked.** A stopband error of 0.0005 means a passband error of 0.0005.

## 3. Define the bands of the two stages

At each stage, only one band is dangerous: the one that folds onto 0–5 kHz.

| Stage | Sample rate | Passband | Stopband | Transition |
| --- | --- | --- | --- | --- |
| 1 | 48 kHz | 0–5 kHz | 19–24 kHz | 14 kHz |
| 2 | 24 kHz | 0–5 kHz | 7–12 kHz | 2 kHz |

For stage 1, the output rate is 24 kHz, so 19 kHz folds to $24 - 19 = 5$ kHz. The range from 5 to
19 kHz can be left alone: it lands outside our band, and stage 2 deals with it.

**This is the big gain of working in two stages.** The first stage runs fast but its transition is
14 kHz wide, so it can be very short. The second stage has a narrow transition, but it runs at half
the speed.

```{warning} What happens between 5 and 7 kHz
At $f_s/4 = 6$ kHz, the symmetry forces the gain of stage 2 to be exactly ½, which is −6 dB. No
halfband filter can have a stopband starting at 6 kHz here.

So a tone between 6 and 7 kHz is only partly removed, and it folds onto **5–6 kHz**. Our 0–5 kHz
band stays clean, but the top 1 kHz of the output spectrum must not be trusted.
```

## 4. Choose the attenuation of each stage

The passband error limit of 0.001 is for the **complete chain**, and the errors of two stages can
add. So we give each stage half of it:

$$\delta = \frac{0.001}{2} = 0.0005 \quad\Rightarrow\quad A = -20\log_{10}(0.0005) \approx 66 \text{ dB}$$

The Kaiser parameter for $A = 66$ dB is

$$\beta = 0.1102\,(66 - 8.7) \approx 6.314$$

## 5. Estimate the two orders

We use the same formula as in the first post, with the sample rate of each stage:

$$N \approx \frac{A - 8}{2.285\,\Delta\omega}, \qquad \Delta\omega = 2\pi\frac{\Delta f}{f_s}$$

**Stage 1**, with $\Delta f = 14$ kHz at 48 kHz:

$$\Delta\omega = 2\pi\frac{14}{48} \approx 1.833, \qquad N_1 \approx \frac{58}{2.285 \times 1.833} \approx 13.9$$

**Stage 2**, with $\Delta f = 2$ kHz at 24 kHz:

$$\Delta\omega = 2\pi\frac{2}{24} \approx 0.5236, \qquad N_2 \approx \frac{58}{2.285 \times 0.5236} \approx 48.5$$

Now there is one extra rule. For a halfband filter, choose the order as

$$N = 4p + 2 \qquad (p = 0, 1, 2, \ldots) \qquad\rightarrow\quad 6, 10, 14, 18, \ldots, 50, \ldots$$

With $N = 4p$, the first and last taps would fall on zeros, and you would store two useless taps.
Rounding up gives:

$$N_1 = 14 \;(15 \text{ taps}), \qquad N_2 = 50 \;(51 \text{ taps})$$

## 6. Build the coefficients

For $n = 0, 1, \ldots, N$, with the Kaiser window $w[n]$ of the first post:

$$h[n] = \frac{1}{2}\operatorname{sinc}\!\left(\frac{n - N/2}{2}\right) w[n]$$

The first stage is short enough to write in full. It is symmetric, so here is one half:

| Tap | $h[7]$, centre | $h[8]$ | $h[9]$ | $h[10]$ | $h[11]$ | $h[12]$ | $h[13]$ | $h[14]$ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Value | 0.5 | 0.29997 | 0 | −0.06085 | 0 | 0.01156 | 0 | −0.00051 |

```{tip} Do not normalise the sum
In the first post we divided the taps by their sum. Here that would move the centre tap away from
exactly 0.5. The gain at 0 Hz is 1.0003 for stage 1 and 1.00003 for stage 2, which is already
inside the error we allowed.
```

## 7. Check the filters

The first post showed that an estimate must be tested. This time it holds:

| Filter | Largest passband error | Worst alias rejection |
| --- | --- | --- |
| Stage 1, 15 taps | 0.00049 | 66.17 dB |
| Stage 2, 51 taps | 0.00059 | 64.63 dB |
| **Complete chain** | **0.00071** | **64.9 dB** |
| Requirement | 0.001 | 60 dB |

Stage 2 alone is a little above its budget of 0.0005. That is not a problem, because the complete
chain is what matters, and it passes.

![Responses of the two stages](images/halfband/fig03_two_stages.svg "Each stage only has to be quiet in its own orange zone. Notice how relaxed stage 1 is between 5 and 19 kHz.")

## 8. Split into two phases

For $M = 2$, the polyphase equation of the first post has two branches:

$$y[m] = \sum_{q} h[2q]\,x[2(m-q)] \;+\; \sum_{q} h[2q+1]\,x[2(m-q) - 1]$$

Look at stage 2. The centre is tap 25, an **odd** index. All the zeros are at an even distance from
the centre, so they also have odd indices:

| Phase | Taps | What is inside |
| --- | --- | --- |
| 0 | $h[0], h[2], \ldots, h[50]$ | 26 taps, all useful |
| 1 | $h[1], h[3], \ldots, h[49]$ | 24 zeros and the centre tap 0.5 |

The whole second sum collapses to a single term. With $c = N/2$ the centre index:

$$
\boxed{\;
y[m] = \sum_{q=0}^{N/2} h[2q]\,x[2(m-q)] \;+\; \frac{1}{2}\,x[2m - c]
\;}
$$

One branch is a filter. The other is **just a delay** and a division by 2, which is a bit shift on
integers.

![Polyphase structure of a halfband filter](images/halfband/fig04_structure.svg "Stage 2. The lower branch has no filter left, only a delay of 12 samples at 12 kHz and a factor of one half.")

## 9. A small example by hand

Take this well-known 7-tap halfband filter, and the same ramp as in the first post,
$x[n] = n + 1$:

$$h = \tfrac{1}{32}\,[-1, 0, 9, 16, 9, 0, -1]$$

We compute $y[4]$, which sits at input index $2 \times 4 = 8$:

| Phase | Taps (× 32) | Samples used | Sum |
| --- | --- | --- | --- |
| 0 | −1, 9, 9, −1 | $x[8] = 9$, $x[6] = 7$, $x[4] = 5$, $x[2] = 3$ | −9 + 63 + 45 − 3 = 96 |
| 1 | 0, 16, 0 | $x[5] = 6$ | 96 |

$$y[4] = \frac{96 + 96}{32} = 6$$

The taps sum to 1 and the delay is 3 samples, so on a ramp we expect $9 - 3 = 6$. It matches. Seven
taps, but only four real multiplications.

## 10. Why it is efficient

Count the multiplications per input sample at 48 kHz. Stage 1 gives one output for 2 inputs, and
stage 2 one output for 4:

$$\frac{8}{2} + \frac{26}{4} = 4 + 6.5 = 10.5$$

Three separate ideas produce this number:

| Idea | What it saves |
| --- | --- |
| Compute only the outputs we keep | the same saving as in the first post |
| Zero taps | almost half of the remaining work |
| Two stages | a short filter at the fast rate |

The taps are also symmetric, $h[n] = h[N-n]$. If you first add the two samples that share a tap,
the multiplications halve again, to 5.25. This trick works for any symmetric FIR filter, so the
comparison below shows both counts.

## 11. Delay

Each stage delays by half its order, at its own sample rate:

$$D = \frac{7}{48{,}000} + \frac{25}{24{,}000} = 0.1458 + 1.0417 = 1.1875 \text{ ms}$$

It is the same at every frequency: a halfband FIR keeps **linear phase**.

## 12. Python example

The script designs both stages, measures the complete chain, and compares the polyphase version
with the direct one.

```python
import numpy as np
from scipy import signal

FS_HZ = 48_000.0
F_PASS = 5_000.0
ERROR_MAX = 1e-3               # complete chain, linear
ALIAS_DB = 60.0                # complete chain


def design_halfband(fs_hz, f_pass, atten_db):
    """Kaiser-window halfband FIR. The order has the form 4p + 2."""
    transition = fs_hz / 2 - 2 * f_pass
    estimate = (atten_db - 8) / (2.285 * 2 * np.pi * transition / fs_hz)
    order = 4 * int(np.ceil((estimate - 2) / 4)) + 2
    d = np.arange(order + 1) - order // 2
    h = 0.5 * np.sinc(d / 2) * np.kaiser(order + 1, signal.kaiser_beta(atten_db))
    h[(d % 2 == 0) & (d != 0)] = 0.0       # remove rounding dust
    return h, estimate


def halfband_decimate(x, h):
    """Two phases: one short FIR, and one pure delay. Zero initial state."""
    even = x[0::2]
    odd = np.concatenate(([0.0], x[1::2]))[:len(even)]     # x[2m - 1]
    delay = (len(h) // 2 - 1) // 2
    delayed = np.concatenate((np.zeros(delay), odd))[:len(even)]
    return signal.lfilter(h[0::2], [1.0], even) + 0.5 * delayed


# ------------------------------------------------------------
# 1. Design: half of the error budget for each stage
# ------------------------------------------------------------
atten_db = -20 * np.log10(ERROR_MAX / 2)
h1, n1 = design_halfband(FS_HZ, F_PASS, atten_db)
h2, n2 = design_halfband(FS_HZ / 2, F_PASS, atten_db)

for name, h, estimate in (("Stage 1", h1, n1), ("Stage 2", h2, n2)):
    print(f"{name}: estimate {estimate:.1f}, order {len(h) - 1}, "
          f"{np.count_nonzero(h[0::2])} taps to multiply, centre {h[len(h) // 2]}")


# ------------------------------------------------------------
# 2. Check the complete chain
# ------------------------------------------------------------
def chain_gain(f_hz):
    _, H1 = signal.freqz(h1, worN=f_hz, fs=FS_HZ)
    _, H2 = signal.freqz(h2, worN=f_hz, fs=FS_HZ / 2)
    return np.abs(H1 * H2)


passband = np.linspace(0, F_PASS, 8_001)
folds_on_band = np.concatenate((np.linspace(7_000, 17_000, 16_001),
                                np.linspace(19_000, 24_000, 8_001)))
error = np.max(np.abs(chain_gain(passband) - 1))
rejection = -20 * np.log10(np.max(chain_gain(folds_on_band)))
print(f"\nPassband error   {error:.5f}")
print(f"Alias rejection  {rejection:.2f} dB")
assert error <= ERROR_MAX and rejection >= ALIAS_DB

# ------------------------------------------------------------
# 3. Polyphase output against the direct calculation
# ------------------------------------------------------------
t = np.arange(4_800) / FS_HZ
x = np.sin(2 * np.pi * 1_000 * t) + 0.5 * np.sin(2 * np.pi * 8_000 * t)

direct = signal.lfilter(h2, [1.0], signal.lfilter(h1, [1.0], x)[::2])[::2]
fast = halfband_decimate(halfband_decimate(x, h1), h2)
np.testing.assert_allclose(fast, direct, rtol=1e-10, atol=1e-10)
print(f"\n{len(x)} samples in, {len(fast)} out. Polyphase and direct agree.")

# The small example of section 9.
h_small = np.array([-1, 0, 9, 16, 9, 0, -1]) / 32
print("y[4] =", halfband_decimate(np.arange(1.0, 14.0), h_small)[4])
```

It prints:

```text
Stage 1: estimate 13.9, order 14, 8 taps to multiply, centre 0.5
Stage 2: estimate 48.5, order 50, 26 taps to multiply, centre 0.5

Passband error   0.00071
Alias rejection  64.90 dB

4800 samples in, 1200 out. Polyphase and direct agree.
y[4] = 6.0
```

## 13. Comparison with the previous filters

All of them go from 48 kHz to 12 kHz and should keep 0–5 kHz.

![Comparison of the three filters](images/halfband/fig05_comparison.svg "The halfband chain and the 105-tap Kaiser filter do almost the same job. The bump near 18 kHz is harmless for our band: it folds onto 5–6 kHz.")

| | CIC4 | Kaiser FIR, stop at 6 kHz | Kaiser FIR, stop at 7 kHz | Two halfband stages |
| --- | --- | --- | --- | --- |
| Taps | none | 187 | 105 | 15 + 51 |
| Largest passband error | 0.68 | 0.00096 | 0.00098 | 0.00071 |
| Worst alias on 0–5 kHz | −21 dB | below −60 dB | −61.3 dB | −64.9 dB |
| Gain at 6 kHz | −14.8 dB | −64.7 dB | −6.0 dB | −6.1 dB |
| Multiplications per input | **0** | 46.75 | 26.25 | **10.5** |
| The same, using symmetry | 0 | 23.5 | 13.25 | 5.25 |
| Additions per input | 5 | 46.5 | 26 | 10.5 |
| Samples in memory | 8 registers | 187 | 105 | 66 |
| Delay | 0.125 ms | 1.94 ms | 1.08 ms | 1.19 ms |
| Linear phase | yes | yes | yes | yes |
| Downsampling factor | any | any | any | powers of 2 |

Read the third and fourth columns first, because they answer the same requirement. The halfband
chain needs **2.5 times fewer multiplications** than the Kaiser filter, for about the same delay.

The second column does more: it also protects 5–6 kHz. Part of the difference between 46.75 and
10.5 is that extra protection, not only the halfband structure.

### Which one should I use?

| Situation | Choice |
| --- | --- |
| Factor 2, 4, 8, … and some free space below the output Nyquist | Halfband stages |
| The band must be clean up to the output Nyquist | Kaiser polyphase FIR |
| Factor 3, 5, or another odd number | Kaiser polyphase FIR |
| Very large factor | CIC first, then halfband stages |

## 14. Summary

| Quantity | Stage 1 | Stage 2 |
| --- | --- | --- |
| Rate | 48 → 24 kHz | 24 → 12 kHz |
| Bands | pass 5, stop 19 kHz | pass 5, stop 7 kHz |
| Estimated order | 13.9 | 48.5 |
| Order used, $4p + 2$ | 14 | 50 |
| Kaiser $\beta$ | 6.31 | 6.31 |
| Taps to multiply | 8 | 26 |
| Multiplications per 48 kHz input | 4 | 6.5 |

The steps, for any other design:

1. Check that the factor is a power of 2, and use one stage per factor of 2.
2. For each stage, find the band that folds onto your signal.
3. Divide the passband error between the stages, and find $A$ and $\beta$.
4. Estimate each order, and round up to the form $4p + 2$.
5. Build the taps with the cutoff at a quarter of the sample rate.
6. Check the **complete chain**.
7. Implement one branch as a short FIR and the other as a delay.

```{seealso} Next: even fewer multiplications
In a halfband FIR, one branch is a delay. The [polyphase IIR filter](post.html?p=polyphase-iir-explained)
puts a tiny recursive filter in each branch instead, and does this job with 6 coefficients in total.
```
