---
title: Polyphase FIR downsampling, explained from scratch
date: 2026-12-27
tags: [dsp, filters, fir, polyphase, python]
excerpt: Design a Kaiser-window FIR filter that takes a signal from 48 kHz to 12 kHz without aliasing, check it, fix it when the textbook estimate falls short, then split it into four phases so you never compute a sample you throw away.
draft: false
---

Reducing the sample rate of a signal looks easy: keep one sample out of four and drop the
rest. Do only that, and high frequencies fold back on top of the signal you wanted to keep.

This post designs the filter that prevents it, one number at a time, and then arranges it in
**polyphase** form so that no work is wasted. The complete chain is:

$$
\text{Input} \;\rightarrow\; \text{Kaiser FIR low-pass filter} \;\rightarrow\;
\text{Downsample by } 4 \;\rightarrow\; \text{Output}
$$

We use one example from start to finish:

| Item | Value |
| --- | --- |
| Input sample rate, $F_s$ | 48,000 Hz |
| Downsampling factor, $M$ | 4 |
| Output sample rate | 12,000 Hz |
| Passband edge | 5,000 Hz |
| Stopband edge | 6,000 Hz |
| Required stopband attenuation | 60 dB |

## 1. Why we must filter first

When we downsample by $M$, the output sample rate becomes

$$F_{\text{out}} = \frac{F_s}{M} = \frac{48{,}000}{4} = 12{,}000 \text{ Hz}$$

The highest frequency this output can represent is half of that, the **output Nyquist
frequency**:

$$F_{\text{Nyquist,out}} = \frac{F_s}{2M} = \frac{48{,}000}{2 \times 4} = 6{,}000 \text{ Hz}$$

Anything above 6 kHz does not disappear. It folds back into the 0–6 kHz range, which is called
**aliasing**. For example, an 8 kHz tone lands at

$$12 \text{ kHz} - 8 \text{ kHz} = 4 \text{ kHz}$$

![Aliasing with and without the filter](images/polyphase/fig01_aliasing.svg "A 1 kHz tone plus an 8 kHz tone. Without a filter, the 8 kHz tone comes back at 4 kHz with its full amplitude. With the filter designed below, it is gone.")

Once the alias sits at 4 kHz, nothing can tell it apart from a real 4 kHz tone. That is why the
filter must come **before** the downsampler.

## 2. Define the frequency bands

| Band | Frequency | Goal |
| --- | --- | --- |
| Passband | 0–5 kHz | Preserve the signal |
| Transition band | 5–6 kHz | Change gradually from pass to stop |
| Stopband | 6 kHz and above | Strongly reduce the signal |

The transition width is

$$\Delta f = f_{\text{stop}} - f_{\text{pass}} = 6{,}000 - 5{,}000 = 1{,}000 \text{ Hz}$$

We need this band because a practical FIR filter cannot go instantly from full pass to full
stop. As we will see, its width decides most of the cost.

```{important} The factor M does not set the filter length by itself
Increasing $M$ lowers the output Nyquist frequency, so you must choose new passband and
stopband edges. Those edges, not $M$ alone, determine the filter order.
```

## 3. Choose the required attenuation

We want the stopband at least $A = 60$ dB below unity gain. As a linear amplitude:

$$\delta = 10^{-A/20} = 10^{-60/20} = 0.001$$

So a tone in the stopband must leave the filter with at most one thousandth of its amplitude.

We also ask the passband to stay within the same 0.001 of unity:

$$0.999 \leq \lvert H(f) \rvert \leq 1.001$$

which is about $\pm 0.0087$ dB. If your two requirements differ, convert both to linear
deviations, use the stricter one for the estimates below, and check both at the end.

## 4. Estimate the filter order

An FIR filter of order $N$ has $L = N + 1$ coefficients, also called **taps**. For a Kaiser
window, the usual estimate is

$$N \approx \frac{A - 8}{2.285\,\Delta\omega}, \qquad \Delta\omega = 2\pi\frac{\Delta f}{F_s}$$

where $\Delta\omega$ is the transition width in radians per sample. The formula is meant for
attenuations above about 21 dB. With our numbers:

$$\Delta\omega = 2\pi \frac{1{,}000}{48{,}000} \approx 0.1309 \text{ rad/sample}$$

$$N \approx \frac{60 - 8}{2.285 \times 0.1309} \approx 173.9 \;\rightarrow\; N = 174$$

That gives 175 taps. Remember that this is an **estimate**. We will test it in section 7.

## 5. Calculate the Kaiser parameter

The parameter $\beta$ controls the shape of the window. A common approximation is

$$
\beta \approx
\begin{cases}
0, & A \leq 21 \\[4pt]
0.5842\,(A-21)^{0.4} + 0.07886\,(A-21), & 21 \lt A \leq 50 \\[4pt]
0.1102\,(A-8.7), & A \gt 50
\end{cases}
$$

For $A = 60$ dB:

$$\beta = 0.1102\,(60 - 8.7) = 5.65326$$

Here is how the design values depend on each other:

- $M$ sets the output sample rate, and so where the stopband must begin.
- $\beta$ comes mainly from the attenuation.
- $N$ comes from the attenuation **and** the transition width.
- A narrower transition needs a larger $N$. Halve $\Delta f$ and $N$ roughly doubles.
- Neither $N$ nor $N + 1$ has to be divisible by $M$.

## 6. Build the coefficients

**Cutoff.** For a window design, start in the middle of the transition band:

$$f_c = \frac{f_{\text{pass}} + f_{\text{stop}}}{2} = \frac{5{,}000 + 6{,}000}{2} = 5{,}500 \text{ Hz}$$

**Ideal response.** For $n = 0, 1, \ldots, N$, the ideal low-pass filter is a sinc centred on
$N/2$:

$$
h_{\text{ideal}}[n] = \frac{2f_c}{F_s}
\operatorname{sinc}\!\left(\frac{2f_c}{F_s}\left(n - \frac{N}{2}\right)\right),
\qquad \operatorname{sinc}(u) = \frac{\sin(\pi u)}{\pi u}, \quad \operatorname{sinc}(0) = 1
$$

For the initial design, $2f_c/F_s = 11/48 \approx 0.22917$ and the centre is $N/2 = 87$:

$$h_{\text{ideal}}[n] = \frac{11}{48}\operatorname{sinc}\!\left(\frac{11}{48}(n - 87)\right)$$

**Kaiser window.** A sinc never ends, so we have to cut it. Cutting it sharply creates large
ripples in the frequency response. The window fades it out smoothly instead:

$$
w[n] = \frac{I_0\!\left(\beta\sqrt{1 - \left(\frac{2n}{N} - 1\right)^2}\right)}{I_0(\beta)},
\qquad 0 \leq n \leq N
$$

$I_0$ is the modified Bessel function of the first kind, order zero. Software computes it for
you.

**Multiply and normalise.** The product gives the raw taps, and dividing by their sum makes the
gain at 0 Hz exactly one:

$$
h_{\text{raw}}[n] = h_{\text{ideal}}[n]\,w[n], \qquad
h[n] = \frac{h_{\text{raw}}[n]}{\sum_{k=0}^{N} h_{\text{raw}}[k]}
$$

![Sinc times Kaiser window](images/polyphase/fig02_window.svg "The ideal response, the window, and their product. The ripples at both ends of the sinc are faded out. Drawn for the final 187-tap filter of the next section.")

The taps are symmetric, $h[n] = h[N - n]$, so the filter has **linear phase**: every frequency
is delayed by the same time.

## 7. Check the filter, because the estimate falls short

This step is easy to skip. I measured the response of the 175-tap design on a dense frequency
grid, and it **misses both requirements**, by a little:

| Order N | Taps | Largest passband error | Smallest stopband attenuation | Result |
| --- | --- | --- | --- | --- |
| 174 (estimate) | 175 | 0.00115 | 59.52 dB | fails both |
| 186 (final) | 187 | 0.00096 | 60.28 dB | passes both |

The fix is simple: increase the order by 2, measure again, and stop when both requirements
hold. The loop ends at $N = 186$.

![Frequency response of the filter](images/polyphase/fig03_response.svg "Top: the final response. Bottom: a close look at the two band edges. The estimated filter (orange) crosses the limits, the final one (blue) stays inside.")

```{tip} The formula is a starting point
From here on we use the final design: $N = 186$, 187 taps, $\beta \approx 5.65$.
```

## 8. Filter and downsample

The FIR filter output is a weighted sum of the last $N + 1$ inputs:

$$v[n] = \sum_{k=0}^{N} h[k]\,x[n-k]$$

Downsampling keeps every $M$-th result, $y[m] = v[mM]$. Put the two together:

$$y[m] = \sum_{k=0}^{N} h[k]\,x[mM - k] = \sum_{k=0}^{186} h[k]\,x[4m - k]$$

This equation already contains the main saving: it computes **only the outputs we keep**. At
startup we assume $x[n] = 0$ for $n \lt 0$, called a **zero initial state**.

## 9. Split the filter into phases

Look at which samples meet which taps. When $m$ increases by one, the input moves by four
samples. So tap $h[0]$ only ever sees $x[0], x[4], x[8], \ldots$, and tap $h[1]$ never sees any
of those. The taps fall naturally into four groups.

Write each index as

$$k = qM + r$$

where $r = 0, 1, \ldots, M-1$ is the **phase**, and $q$ selects a tap inside that phase. For
$M = 4$:

$$
\begin{aligned}
h_0[q] &= h[4q] \\
h_1[q] &= h[4q+1] \\
h_2[q] &= h[4q+2] \\
h_3[q] &= h[4q+3]
\end{aligned}
$$

It is like dealing cards to four players: one tap each, then around again.

![The 187 taps dealt into four phases](images/polyphase/fig04_phases.svg "Each colour is one phase. Together the four phases contain every tap exactly once.")

For $N = 186$ the groups are:

| Phase | Coefficients | Number of taps |
| --- | --- | --- |
| $r = 0$ | $h[0], h[4], \ldots, h[184]$ | 47 |
| $r = 1$ | $h[1], h[5], \ldots, h[185]$ | 47 |
| $r = 2$ | $h[2], h[6], \ldots, h[186]$ | 47 |
| $r = 3$ | $h[3], h[7], \ldots, h[183]$ | 46 |

The total is $47 + 47 + 47 + 46 = 187$. The phases do not need equal lengths. In general, $q$
runs from 0 to

$$q_{\max} = \left\lfloor \frac{N - r}{M} \right\rfloor$$

For phase 2, that is $\lfloor (186 - 2)/4 \rfloor = 46$, and the last tap is
$h[4 \times 46 + 2] = h[186]$.

### The polyphase equation

Substitute $k = qM + r$ into the equation of section 8:

$$
\boxed{\;
y[m] = \sum_{r=0}^{M-1} \; \sum_{q=0}^{\lfloor (N-r)/M \rfloor}
h[qM + r]\; x[(m-q)M - r]
\;}
$$

Take one term to see it work. With $M = 4$, $r = 2$ and $q = 3$:

$$h[4 \times 3 + 2]\,x[4(m-3) - 2] = h[14]\,x[4m - 14]$$

which is exactly the $k = 14$ term of the original sum. Nothing was approximated. We only
changed the order of the additions.

![Polyphase structure](images/polyphase/fig05_structure.svg "Each branch receives the input delayed by r samples, keeps one sample in four, and filters it with its own short set of taps. The four results are added.")

## 10. A small example by hand

Take a filter with only 8 taps, and a ramp as input:

$$h = \tfrac{1}{20}\,[1, 2, 3, 4, 4, 3, 2, 1], \qquad x = [1, 2, 3, 4, 5, 6, 7, 8, 9, \ldots]$$

so $x[n] = n + 1$. We compute the output $y[2]$, which sits at input index $4 \times 2 = 8$. Each
phase has two taps:

| Phase | Taps (× 20) | Samples used | Sum |
| --- | --- | --- | --- |
| 0 | 1, 4 | $x[8] = 9$, $x[4] = 5$ | 9 + 20 = 29 |
| 1 | 2, 3 | $x[7] = 8$, $x[3] = 4$ | 16 + 12 = 28 |
| 2 | 3, 2 | $x[6] = 7$, $x[2] = 3$ | 21 + 6 = 27 |
| 3 | 4, 1 | $x[5] = 6$, $x[1] = 2$ | 24 + 2 = 26 |

$$y[2] = \frac{29 + 28 + 27 + 26}{20} = \frac{110}{20} = 5.5$$

We can check this. The taps are symmetric and sum to 1, so on a ramp the filter only adds its
delay of $7/2 = 3.5$ samples: $9 - 3.5 = 5.5$. It matches.

## 11. Why polyphase is efficient

| Method | Multiplications per input sample |
| --- | --- |
| Filter every sample, then discard three of four | 187 |
| Compute only the outputs we keep | 187 / 4 = 46.75 |

That is a fourfold saving, and in general the saving is $M$.

```{important} There is no second fourfold saving
Polyphase does not beat a direct implementation that already computes only the kept outputs.
Both do the same 187 multiplications per output. What polyphase gives you is a clean way to
**organise** that work: every branch runs at the low output rate, with short filters that can
also run in parallel.
```

## 12. Filter delay

A symmetric FIR filter of order $N$ delays the signal by $D = N/2$ input samples:

$$D = \frac{186}{2} = 93 \text{ samples} = \frac{93}{48{,}000} \text{ s} = 1.9375 \text{ ms}$$

At the output rate this is $93/4 = 23.25$ samples. It does not have to be an integer. If you
need precise alignment with another signal, work in seconds or in input samples.

## 13. Complete Python example

The script estimates $N$ and $\beta$, designs the filter, increases the order until the checks
pass, then confirms that the polyphase equation and the direct method give the same output.

```bash
pip install numpy scipy
```

```python
import numpy as np
from scipy import signal

# ------------------------------------------------------------
# 1. Design requirements
# ------------------------------------------------------------
Fs = 48_000.0       # Input sample rate, Hz
M = 4               # Downsampling factor
f_pass = 5_000.0    # Passband edge, Hz
f_stop = 6_000.0    # Stopband edge, Hz
A = 60.0            # Required attenuation, dB

# Same maximum linear deviation for the passband and the stopband.
delta_pass = 10 ** (-A / 20)
delta_stop = 10 ** (-A / 20)

Fout = Fs / M
output_nyquist = Fout / 2
if not (0 < f_pass < f_stop <= output_nyquist):
    raise ValueError("Choose 0 < f_pass < f_stop <= output Nyquist.")

transition_hz = f_stop - f_pass
cutoff_hz = (f_pass + f_stop) / 2

# ------------------------------------------------------------
# 2. Estimate the order N and the Kaiser parameter beta
# ------------------------------------------------------------
delta_omega = 2 * np.pi * transition_hz / Fs
N_estimate = int(np.ceil((A - 8) / (2.285 * delta_omega)))

if A <= 21:
    beta = 0.0
elif A <= 50:
    beta = 0.5842 * (A - 21) ** 0.4 + 0.07886 * (A - 21)
else:
    beta = 0.1102 * (A - 8.7)

# An even order gives an odd number of taps.
# This is convenient, not a requirement from M.
N = N_estimate + (N_estimate % 2)


# ------------------------------------------------------------
# 3. Design the filter and check it
# ------------------------------------------------------------
def design_filter(order):
    """Return order + 1 Kaiser-window FIR coefficients."""
    return signal.firwin(
        numtaps=order + 1,
        cutoff=cutoff_hz,
        window=("kaiser", beta),
        pass_zero="lowpass",
        scale=True,
        fs=Fs,
    )


def measure_response(h):
    """Worst passband error and stopband peak on a dense grid."""
    grid = np.unique(np.concatenate((
        np.linspace(0, Fs / 2, 131_073),
        [f_pass, f_stop],          # include the band edges exactly
    )))
    freqs, H = signal.freqz(h, worN=grid, fs=Fs)
    magnitude = np.abs(H)
    pass_error = np.max(np.abs(magnitude[freqs <= f_pass] - 1.0))
    stop_peak = np.max(magnitude[freqs >= f_stop])
    return pass_error, stop_peak


while True:
    h = design_filter(N)
    pass_error, stop_peak = measure_response(h)
    print(f"N = {N}: passband error {pass_error:.5f}, "
          f"attenuation {-20 * np.log10(stop_peak):.2f} dB")
    if pass_error <= delta_pass and stop_peak <= delta_stop:
        break
    N += 2                         # keep an odd number of taps

print(f"\nEstimated order: {N_estimate}")
print(f"Final order:     {N} ({len(h)} taps), beta = {beta:.5f}")
print(f"Group delay:     {N / (2 * Fs) * 1000:.4f} ms")
print(f"Phase lengths:   {[len(h[r::M]) for r in range(M)]}")

# ------------------------------------------------------------
# 4. Test signal: 1 kHz (keep) + 8 kHz (would alias to 4 kHz)
# ------------------------------------------------------------
t = np.arange(int(Fs * 0.1)) / Fs
x = np.sin(2 * np.pi * 1_000 * t) + 0.5 * np.sin(2 * np.pi * 8_000 * t)

# Reference: filter everything, then keep every M-th sample.
y_reference = signal.lfilter(h, [1.0], x)[::M]


# ------------------------------------------------------------
# 5. Educational polyphase implementation
# ------------------------------------------------------------
def polyphase_downsample(x, h, M):
    """
    y[m] = sum_r sum_q h[q*M + r] * x[(m - q)*M - r]

    Zero initial state. Same output length as lfilter(h, 1, x)[::M].
    Written for clarity, not for speed.
    """
    phases = [h[r::M] for r in range(M)]
    y = np.zeros((len(x) + M - 1) // M)

    for m in range(len(y)):
        total = 0.0
        for r, phase in enumerate(phases):
            for q, coefficient in enumerate(phase):
                index = (m - q) * M - r
                if index >= 0:     # negative index: zero initial state
                    total += coefficient * x[index]
        y[m] = total
    return y


y_polyphase = polyphase_downsample(x, h, M)
np.testing.assert_allclose(y_polyphase, y_reference, rtol=1e-10, atol=1e-10)

print(f"\nInput samples:   {len(x)}")
print(f"Output samples:  {len(y_polyphase)}")
print("Polyphase and direct outputs agree.")

# The small example of section 10.
h_small = np.array([1, 2, 3, 4, 4, 3, 2, 1]) / 20
print("y[2] =", round(polyphase_downsample(np.arange(1.0, 14.0), h_small, 4)[2], 6))
```

It prints:

```text
N = 174: passband error 0.00115, attenuation 59.52 dB
N = 176: passband error 0.00116, attenuation 60.02 dB
N = 178: passband error 0.00111, attenuation 60.31 dB
N = 180: passband error 0.00095, attenuation 59.87 dB
N = 182: passband error 0.00086, attenuation 59.50 dB
N = 184: passband error 0.00093, attenuation 59.81 dB
N = 186: passband error 0.00096, attenuation 60.28 dB

Estimated order: 174
Final order:     186 (187 taps), beta = 5.65326
Group delay:     1.9375 ms
Phase lengths:   [47, 47, 47, 46]

Input samples:   4800
Output samples:  1200
Polyphase and direct outputs agree.
y[2] = 5.5
```

The 8 kHz tone is reduced by about 88 dB before it can alias, and the two methods agree to
floating-point precision.

```{note} What the check does and does not prove
The response is measured on 131,073 frequencies. That is a strong practical check, but a grid is
not a mathematical proof about every frequency between its points.
```

## 14. Practical notes

- **Streaming.** For a continuous stream, do not restart the filter at zero for each block. Keep
  the previous input samples, and remember where the next output falls among the four phases.
  Otherwise you get errors at the block boundaries.
- **End of a finite signal.** The script stops with the last input sample. To get the tail of
  the filter as well, append zeros before filtering.
- **Speed.** The loop above shows the maths and is slow. In real Python code use
  `scipy.signal.upfirdn(h, x, up=1, down=M)`, which applies the same polyphase idea in compiled
  code. It also returns the tail.

## 15. Summary

| Quantity | First estimate | Final design |
| --- | --- | --- |
| Order $N$ | 174 | 186 |
| Taps | 175 | 187 |
| Kaiser $\beta$ | 5.65 | 5.65 |
| Cutoff | 5.5 kHz | 5.5 kHz |
| Stopband attenuation | 59.52 dB | 60.28 dB |
| Meets the requirements | no | yes |
| Taps per phase | 44, 44, 44, 43 | 47, 47, 47, 46 |
| Delay | 1.8125 ms | 1.9375 ms |

The steps, for any other design:

1. Choose $M$ and calculate the output Nyquist frequency.
2. Choose the passband, the stopband and the attenuation.
3. Estimate $N$ and $\beta$.
4. Calculate the Kaiser-window coefficients.
5. Check the real frequency response, and increase $N$ if needed.
6. Split the coefficients into $M$ phases.
7. Compute only the output samples you keep.

```{seealso} Next: a filter with no multiplications
The [CIC filter](post.html?p=cic-filter-explained) does the same job using only additions and
subtractions. That post builds it from one stage to four, then compares it with the filter
designed here.
```
