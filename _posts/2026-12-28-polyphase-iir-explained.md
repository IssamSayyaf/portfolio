---
title: The polyphase IIR filter, explained from scratch
date: 2026-12-28
tags: [dsp, filters, iir, halfband, polyphase, python]
excerpt: Two chains of all-pass filters that remove nothing on their own become a sharp low-pass filter when you add them. Six coefficients take 48 kHz to 12 kHz with 60 dB of alias rejection. The price is phase. With a full comparison against the Kaiser FIR, CIC4 and halfband FIR.
draft: false
---

The [halfband FIR](post.html?p=halfband-polyphase-explained) of the previous post needed 34 taps to
multiply, spread over two stages. The filter in this post does the same job with **6
coefficients**.

It gets there with feedback: it is an IIR filter, so each output reuses earlier outputs. Normally,
feedback and polyphase do not go together. We will see why, how a special structure solves it, and
what you lose in exchange.

The chain and the requirements are exactly those of the previous post:

$$
48 \text{ kHz} \;\rightarrow\; \text{IIR halfband 1} \;\rightarrow\; \downarrow 2 \;\rightarrow\;
24 \text{ kHz} \;\rightarrow\; \text{IIR halfband 2} \;\rightarrow\; \downarrow 2 \;\rightarrow\;
12 \text{ kHz}
$$

| Item | Value |
| --- | --- |
| Input and output sample rates | 48,000 Hz and 12,000 Hz |
| Passband | 0–5 kHz, error at most 0.001 |
| Alias rejection over 0–5 kHz | 60 dB |
| Stage 1, at 48 kHz | pass 5 kHz, stop 19 kHz |
| Stage 2, at 24 kHz | pass 5 kHz, stop 7 kHz |

```{note} Notation, once
$f_s$ is the sample rate of the stage we are looking at, and $n$ is the order of its filter. A delay
of one sample is written $z^{-1}$, and a delay of two samples $z^{-2}$. The letter $a$ is always an
all-pass coefficient.
```

## 1. The problem with feedback

The efficiency of polyphase comes from one idea: do not compute the outputs you will throw away. In
an FIR filter that is easy, because each output depends only on inputs.

Now take the simplest IIR low-pass filter:

$$v[n] = b\,x[n] + a\,v[n-1]$$

To get $v[8]$ you need $v[7]$, and for that $v[6]$. You cannot skip any output, even if you only
keep one in two.

The solution is a filter whose feedback jumps **two samples at a time**:

$$v[n] = \ldots + a\,v[n-2]$$

Now even outputs only need even outputs. The odd ones can be skipped. The question is whether we can
build a good low-pass filter with only this kind of feedback. We can, using all-pass filters.

## 2. The all-pass filter

An all-pass section with a two-sample delay is

$$v[n] = a\,\big(x[n] - v[n-2]\big) + x[n-2]$$

or, written as a transfer function,

$$A(z) = \frac{a + z^{-2}}{1 + a\,z^{-2}}$$

It uses one coefficient, one multiplication and two additions. Its name says what it does to
amplitudes: **nothing**. The top and the bottom contain the same numbers in opposite order, so their
magnitudes are equal at every frequency:

$$\lvert A(f) \rvert = 1 \quad \text{for every } f$$

What it changes is the **phase**. It delays some frequencies more than others, and $a$ controls
which ones.

A filter that lets everything through does not sound useful. But one is not meant to work alone.

## 3. Two all-pass branches make a low-pass filter

Send the signal through two different all-pass chains and take the average:

$$H(z) = \frac{1}{2}\Big[A_0(z) + z^{-1} A_1(z)\Big]$$

Think of two people pushing a swing. If they push together, their efforts add. If they push in
opposite directions, nothing moves. Here:

- In the passband, the two branches have the **same phase**. Their average is the full signal.
- In the stopband, the phases differ by **half a turn** ($\pi$). Their average is zero.

![Phases of the two branches](images/polyphase-iir/fig01_phases.svg "The second stage of our design. Up to 5 kHz the two branches stay together. Around 6 kHz one of them turns away, and above 7 kHz they are opposite.")

With a phase difference $\varphi(f)$ between the branches, the gain is simply

$$\lvert H(f) \rvert = \left\lvert \cos\frac{\varphi(f)}{2} \right\rvert$$

So designing the filter means choosing the coefficients that make the phase difference jump from 0
to $\pi$ as fast as needed, and stay close to those values elsewhere.

## 4. It is also a halfband filter

All the sections only contain $z^{-2}$, and one branch has an extra $z^{-1}$. This gives a symmetry
around $f_s/4$, as for the halfband FIR, but between **squared** gains:

$$\lvert H(f) \rvert^2 + \left\lvert H\!\left(\frac{f_s}{2} - f\right) \right\rvert^2 = 1$$

Compare the two kinds of halfband filter:

| | Halfband FIR | Halfband IIR |
| --- | --- | --- |
| Rule | gains add to 1 | squared gains add to 1 |
| Gain at $f_s/4$ | ½, or −6 dB | 0.707, or −3 dB |
| Stopband error 0.001 gives a passband error of | 0.001 | 0.0000005 |

The last line is remarkable. If the stopband gain is $\delta$, the passband gain is
$\sqrt{1 - \delta^2} \approx 1 - \delta^2/2$. **A good stopband gives an almost perfect passband
for free.**

```{warning} The 5–7 kHz limit is the same
The stopband again starts at $f_s/2 - f_{\text{pass}}$, which is 7 kHz for stage 2. Tones between 6
and 7 kHz fold onto 5–6 kHz, so only 0–5 kHz of the output is protected.
```

## 5. Choose the order

The sharpest filter of this kind is an **elliptic** filter with matched band edges. Its order $n$ is
odd, and it needs

$$\frac{n - 1}{2} \text{ coefficients}$$

The attenuation can be calculated in advance. First describe how narrow the transition is with a
number $k$, and turn it into a second number $q$:

$$
k = \tan^2\!\left(\frac{\pi f_{\text{pass}}}{f_s}\right), \qquad
q = \exp\!\left(-\pi\,\frac{K\big(\sqrt{1-k^2}\big)}{K(k)}\right)
$$

$K$ is the complete elliptic integral of the first kind. Like the Bessel function of the Kaiser
window, it is one call in SciPy. Then

$$A \approx 10\log_{10}\!\left(1 + \frac{1}{4\,q^{\,n/2}}\right)$$

For our two stages:

| Stage | $k$ | $q$ | n = 3 | n = 5 | n = 7 | n = 9 |
| --- | --- | --- | --- | --- | --- | --- |
| 1, at 48 kHz | 0.1152 | 0.00084 | 40.2 dB | **70.9 dB** | | |
| 2, at 24 kHz | 0.5888 | 0.0266 | | 33.4 dB | 49.1 dB | **64.9 dB** |

We need at least 60 dB, so $n_1 = 5$ and $n_2 = 9$. That is 2 coefficients for the first stage and 4
for the second. As in the previous post, the wide transition of stage 1 makes it very small.

## 6. Find the coefficients

A halfband elliptic filter has a useful property: all its poles are on the imaginary axis. A section
$1 + a z^{-2}$ has its poles at $\pm j\sqrt{a}$. So we let SciPy design the elliptic filter, and read
the coefficients directly:

$$a = \lvert \text{pole} \rvert^2$$

Sort them from small to large and deal them to the two branches in turn, like cards:

| Stage | Branch 0 | Branch 1 |
| --- | --- | --- |
| 1 | 0.126620 | 0.565796 |
| 2 | 0.089698, 0.577350 | 0.310919, 0.850670 |

These six numbers are the entire filter.

## 7. Check the filters

| | Largest passband error | Worst alias rejection |
| --- | --- | --- |
| Complete chain | 0.0000002 | 64.88 dB |
| Requirement | 0.001 | 60 dB |

![Responses of the two stages](images/polyphase-iir/fig03_two_stages.svg "All the ripples of a stage reach the same height. That is the mark of an elliptic design: no attenuation is wasted.")

The passband error is about 5,000 times smaller than the limit, as section 4 promised.

## 8. Move the filters after the downsampler

Every section has $z^{-2}$: a delay of two samples before the downsampler. After it, that is a delay
of **one** sample. This is the Noble identity that we used for the CIC comb. The section becomes

$$v[m] = a\,\big(u[m] - v[m-1]\big) + u[m-1]$$

where $u$ is the input of the section. The two branches receive the even and the odd samples:

$$u_0[m] = x[2m], \qquad u_1[m] = x[2m - 1]$$

and the output is the average of the two chains:

$$
\boxed{\; y[m] = \frac{1}{2}\Big(\text{chain}_0(u_0)[m] + \text{chain}_1(u_1)[m]\Big) \;}
$$

![Polyphase IIR structure](images/polyphase-iir/fig02_structure.svg "Stage 2 in full. All four all-pass sections run at the low output rate. There is nothing else to compute.")

Each input sample enters only one branch, and no discarded output is ever computed. The problem of
section 1 is solved.

## 9. A small example by hand

The smallest filter of this family has one coefficient, $a = 1/3$, in branch 0, and nothing in
branch 1:

$$H(z) = \frac{1}{2}\left[\frac{\frac{1}{3} + z^{-2}}{1 + \frac{1}{3}z^{-2}} + z^{-1}\right]$$

It is a third-order Butterworth filter with its −3 dB point at $f_s/4$. Feed it a constant,
$x[n] = 1$, starting from zero:

| m | Branch 0: $v[m] = \frac{1}{3}(u[m] - v[m-1]) + u[m-1]$ | Branch 1: $x[2m-1]$ | Output |
| --- | --- | --- | --- |
| 0 | ⅓ (1 − 0) + 0 = 0.3333 | 0 | 0.1667 |
| 1 | ⅓ (1 − 0.3333) + 1 = 1.2222 | 1 | 1.1111 |
| 2 | ⅓ (1 − 1.2222) + 1 = 0.9259 | 1 | 0.9630 |
| 3 | ⅓ (1 − 0.9259) + 1 = 1.0247 | 1 | 1.0123 |

After the first sample, the output goes above 1, then below, and each error is 3 times smaller than
the one before. It approaches 1 but never reaches it exactly. That is the "infinite" in *infinite impulse response*,
and it is different from the FIR filters, which settle completely after their last tap.

## 10. Why it is efficient

One all-pass section costs 1 multiplication and 2 additions. Per input sample at 48 kHz:

$$\text{Multiplications:} \quad \frac{2}{2} + \frac{4}{4} = 2$$

$$\text{Additions:} \quad \frac{2 \times 2 + 1}{2} + \frac{4 \times 2 + 1}{4} = 2.5 + 2.25 = 4.75$$

The extra 1 in each stage is the final sum of the two branches. That is fewer additions than CIC4,
and only 2 multiplications.

## 11. The price: phase

An FIR filter with symmetric taps delays every frequency by the same time. This filter does not. Its
delay grows toward the edge of the passband:

| Frequency | Polyphase IIR | Halfband FIR |
| --- | --- | --- |
| near 0 Hz | 0.124 ms | 1.188 ms |
| 3 kHz | 0.158 ms | 1.188 ms |
| 4 kHz | 0.200 ms | 1.188 ms |
| 5 kHz | 0.304 ms | 1.188 ms |

![Delay and step response](images/polyphase-iir/fig04_delay_step.svg "Left: the IIR delay is not constant, but it is always much smaller. Right: the FIR rings on both sides of a step, symmetrically. The IIR reacts almost at once and rings only afterwards.")

Whether this matters depends on what comes next:

- **It rarely matters** for energy, level or spectrum magnitude, or for a control loop, where a small
  delay is worth much more than a constant one.
- **It matters** when the exact shape of a waveform is important, or when you compare signals that
  went through **different** filters.

If all your channels use the same filter, they all get the same phase change, so differences between
channels are preserved.

## 12. Stability and word length

Feedback can make a filter unstable. Here the rule is simple: each section is stable when
$\lvert a \rvert \lt 1$. All six coefficients are between 0 and 0.86.

Rounding the coefficients is also safer than in most IIR filters. A section with a rounded $a$ is
**still exactly all-pass**: only its phase moves a little. I rounded all six coefficients and
measured the chain again:

| Bits after the binary point | Worst alias rejection | Meets 60 dB |
| --- | --- | --- |
| 7 | 44.8 dB | no |
| 9 | 59.3 dB | no |
| 11 | 62.6 dB | yes |
| 15 | 64.8 dB | yes |

The passband error stays below 0.00002 in every case. Coefficients in 16-bit format (Q15) are
comfortable.

```{warning} On a fixed-point chip
- Signals **inside** the feedback need extra care. Rounding errors go around the loop, and can leave
  a small oscillation when the input is silent. Keep a few more fractional bits in the state than in
  the input.
- Leave headroom. Our step response peaks at 1.17, so an input at full scale would clip.
- Unlike in a CIC, do not count on wraparound to save you.
```

## 13. Python example

The script designs both stages, measures the chain, and compares the polyphase version with the
full-rate filter.

```python
import numpy as np
from scipy import signal, special

FS_HZ = 48_000.0
F_PASS = 5_000.0
ERROR_MAX = 1e-3               # complete chain, linear
ALIAS_DB = 60.0                # complete chain


def predicted_atten_db(order, fs_hz, f_pass):
    """Attenuation of an elliptic halfband filter of odd order."""
    k = np.tan(np.pi * f_pass / fs_hz) ** 2
    # SciPy's elliptic integrals take the parameter k**2.
    q = np.exp(-np.pi * special.ellipkm1(k**2) / special.ellipk(k**2))
    return 10 * np.log10(1 + 1 / (4 * q ** (order / 2)))


def design_allpass(fs_hz, f_pass, atten_db):
    """Return (order, coefficients) of the smallest halfband IIR."""
    order = 3
    while predicted_atten_db(order, fs_hz, f_pass) < atten_db:
        order += 2
    rs = predicted_atten_db(order, fs_hz, f_pass)
    rp = -10 * np.log10(1 - 10 ** (-rs / 10))      # matched passband
    _, poles, _ = signal.ellip(order, rp, rs, f_pass, fs=fs_hz, output="zpk")
    # One pole at zero, then pairs +-j*sqrt(a): keep one of each pair.
    return order, np.sort(np.abs(poles) ** 2)[1::2]


def two_branches(u0, u1, coefs, delay):
    """Average of two all-pass chains. delay is 2 before, 1 after the downsampler."""
    branch = [u0, u1]
    gap = [0.0] * (delay - 1)
    for i, a in enumerate(coefs):
        branch[i % 2] = signal.lfilter([a, *gap, 1.0], [1.0, *gap, a],
                                       branch[i % 2])
    return 0.5 * (branch[0] + branch[1])


def iir_decimate(x, coefs):
    """Polyphase version: everything runs at the low rate."""
    even = x[0::2]
    odd = np.concatenate(([0.0], x[1::2]))[:len(even)]     # x[2m - 1]
    return two_branches(even, odd, coefs, delay=1)


def full_rate(x, coefs):
    """Reference: the same filter at the high rate, nothing skipped."""
    return two_branches(x, np.concatenate(([0.0], x[:-1])), coefs, delay=2)


def gain(f_hz, fs_hz, coefs):
    z2 = np.exp(-4j * np.pi * f_hz / fs_hz)                # two samples
    branch = [np.ones_like(z2), np.exp(-2j * np.pi * f_hz / fs_hz)]
    for i, a in enumerate(coefs):
        branch[i % 2] = branch[i % 2] * (a + z2) / (1 + a * z2)
    return np.abs(branch[0] + branch[1]) / 2


# ------------------------------------------------------------
# 1. Design
# ------------------------------------------------------------
n1, a1 = design_allpass(FS_HZ, F_PASS, ALIAS_DB)
n2, a2 = design_allpass(FS_HZ / 2, F_PASS, ALIAS_DB)
print(f"Stage 1: order {n1}, coefficients {np.round(a1, 6)}")
print(f"Stage 2: order {n2}, coefficients {np.round(a2, 6)}")

# ------------------------------------------------------------
# 2. Check the complete chain, then with rounded coefficients
# ------------------------------------------------------------
passband = np.linspace(0, F_PASS, 8_001)
folds_on_band = np.concatenate((np.linspace(7_000, 17_000, 16_001),
                                np.linspace(19_000, 24_000, 8_001)))


def measure(c1, c2):
    g_pass = gain(passband, FS_HZ, c1) * gain(passband, FS_HZ / 2, c2)
    g_fold = gain(folds_on_band, FS_HZ, c1) * gain(folds_on_band, FS_HZ / 2, c2)
    return np.max(np.abs(g_pass - 1)), -20 * np.log10(np.max(g_fold))


error, rejection = measure(a1, a2)
print(f"\nPassband error   {error:.1e}")
print(f"Alias rejection  {rejection:.2f} dB")
assert error <= ERROR_MAX and rejection >= ALIAS_DB

for bits in (7, 9, 11, 15):
    scale = 2 ** bits
    e, r = measure(np.round(a1 * scale) / scale, np.round(a2 * scale) / scale)
    print(f"  {bits:2d} fractional bits: {r:.1f} dB, passband error {e:.1e}")

# ------------------------------------------------------------
# 3. Polyphase output against the full-rate filter
# ------------------------------------------------------------
t = np.arange(4_800) / FS_HZ
x = np.sin(2 * np.pi * 1_000 * t) + 0.5 * np.sin(2 * np.pi * 8_000 * t)

direct = full_rate(full_rate(x, a1)[::2], a2)[::2]
fast = iir_decimate(iir_decimate(x, a1), a2)
np.testing.assert_allclose(fast, direct, rtol=1e-10, atol=1e-10)
print(f"\n{len(x)} samples in, {len(fast)} out. Polyphase and full rate agree.")

# The small example of section 9.
print("Constant input:", np.round(iir_decimate(np.ones(8), [1 / 3]), 4))
```

It prints:

```text
Stage 1: order 5, coefficients [0.12662  0.565796]
Stage 2: order 9, coefficients [0.089698 0.310919 0.57735  0.85067 ]

Passband error   2.0e-07
Alias rejection  64.88 dB
   7 fractional bits: 44.8 dB, passband error 1.7e-05
   9 fractional bits: 59.3 dB, passband error 6.3e-07
  11 fractional bits: 62.6 dB, passband error 2.9e-07
  15 fractional bits: 64.8 dB, passband error 2.1e-07

4800 samples in, 1200 out. Polyphase and full rate agree.
Constant input: [0.1667 1.1111 0.963  1.0123]
```

## 14. Comparison of all the filters

Every filter goes from 48 kHz to 12 kHz and should keep 0–5 kHz.

![Comparison of all filters](images/polyphase-iir/fig05_comparison.svg "Three of the four filters protect the 0–5 kHz band by 60 dB. In the passband, the IIR error is too small to see.")

**Quality**

| | Kaiser FIR, stop at 6 kHz | Kaiser FIR, stop at 7 kHz | CIC4 | Halfband FIR | Polyphase IIR |
| --- | --- | --- | --- | --- | --- |
| Largest passband error | 0.00096 | 0.00098 | 0.68 | 0.00071 | **0.0000002** |
| Worst alias on 0–5 kHz | below −60 dB | −61.3 dB | −21 dB | −64.9 dB | −64.9 dB |
| Gain at 6 kHz | **−64.7 dB** | −6.0 dB | −14.8 dB | −6.1 dB | −3.0 dB |
| Linear phase | yes | yes | yes | yes | **no** |

**Cost**

| | Kaiser FIR, stop at 6 kHz | Kaiser FIR, stop at 7 kHz | CIC4 | Halfband FIR | Polyphase IIR |
| --- | --- | --- | --- | --- | --- |
| Multiplications per input | 46.75 | 26.25 | **0** | 10.5 | 2 |
| The same, using symmetry | 23.5 | 13.25 | 0 | 5.25 | 2 |
| Additions per input | 46.5 | 26 | 5 | 10.5 | **4.75** |
| Values in memory | 187 | 105 | **8** | 66 | about 12 |
| Delay | 1.94 ms | 1.08 ms | **0.125 ms** | 1.19 ms | 0.12–0.30 ms |

Three remarks to read it correctly:

- The first column is the only one that is also clean between 5 and 6 kHz. It solves a harder
  problem.
- CIC4 is the cheapest, but it does not meet the requirement here. It belongs in front of the others
  when the factor is large.
- For the same requirement, the polyphase IIR needs about **5 times fewer multiplications** than the
  halfband FIR (2.6 times if the FIR uses its symmetry), and about 5 times less memory.

### Which one should I use?

| Situation | Choice |
| --- | --- |
| Waveform shape or exact timing matters | Halfband FIR or Kaiser FIR |
| Lowest power, and phase does not matter | Polyphase IIR |
| Low delay with good alias rejection | Polyphase IIR |
| Clean up to the output Nyquist | Kaiser polyphase FIR |
| Factor that is not a power of 2 | Kaiser polyphase FIR |
| Very large factor | CIC first, then one of the others |

## 15. Summary

| Quantity | Stage 1 | Stage 2 |
| --- | --- | --- |
| Rate | 48 → 24 kHz | 24 → 12 kHz |
| Bands | pass 5, stop 19 kHz | pass 5, stop 7 kHz |
| Order $n$ | 5 | 9 |
| Coefficients | 2 | 4 |
| Predicted attenuation | 70.9 dB | 64.9 dB |
| Multiplications per 48 kHz input | 1 | 1 |

The steps, for any other design:

1. Use one stage per factor of 2, and find the band that folds onto your signal.
2. Calculate $k$ and $q$ for each stage, and choose the smallest odd order $n$ that reaches your
   attenuation.
3. Design the elliptic halfband filter, and read $a = \lvert \text{pole} \rvert^2$.
4. Sort the coefficients and deal them to the two branches.
5. Check the **complete chain**, with the coefficients already rounded.
6. Run both branches after the downsampler.
7. Look at the delay curve, and decide if your application accepts it.

```{seealso} The complete series
1. [Polyphase FIR downsampling](post.html?p=polyphase-fir-explained): the general and precise solution.
2. [The CIC filter](post.html?p=cic-filter-explained): no multiplications, for large factors.
3. [The halfband polyphase filter](post.html?p=halfband-polyphase-explained): half of the taps are zero.
4. This post: all-pass branches, with the fewest multiplications of the filters here that reach 60 dB.
```
