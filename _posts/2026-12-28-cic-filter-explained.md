---
title: The CIC filter, from one stage to CIC4
date: 2026-12-28
tags: [dsp, filters, cic, polyphase, python]
excerpt: A downsampling filter with no multiplications and no stored coefficients. Built from a moving sum, one stage at a time up to CIC4, with worked numbers, bit growth, and a measured comparison against a polyphase FIR.
draft: false
---

In the [previous post](post.html?p=polyphase-fir-explained) we designed a polyphase FIR filter
that takes a signal from 48 kHz to 12 kHz. It works very well, and it costs 187 multiplications
per output sample.

The **CIC filter** (cascaded integrator-comb) does the same kind of job with **zero
multiplications** and no stored coefficients: only additions and subtractions. That is why it
often comes first after a very fast converter, such as the one behind a digital microphone.

It is not free, though. We will build it one stage at a time, from CIC1 to CIC4, see exactly
what each stage buys and costs, and finish with a direct comparison of the two filters.

```{note} Notation, once
$R$ is the downsampling factor (called $M$ in the previous post), $K$ the number of stages, and
$B$ a number of bits. We keep the same example: $F_s = 48$ kHz, $R = 4$, output at 12 kHz, signal
of interest from 0 to 5 kHz. The comb delay is one output sample throughout.
```

## 1. Start with a moving sum

The simplest low-pass filter adds the last $R$ samples:

$$v[n] = x[n] + x[n-1] + x[n-2] + x[n-3]$$

It is an FIR filter whose four taps are all equal to 1, so there is nothing to multiply. Slow
signals add up, and fast ones partly cancel.

![Moving sum and its frequency response](images/cic/fig01_moving_sum.svg "Left: four equal taps. Right: the gain. It is exactly zero at 12 and 24 kHz.")

Its gain at 0 Hz is $R = 4$. Divided by that value, the magnitude response is

$$\lvert H(f) \rvert = \left\lvert \frac{\sin(\pi R f / F_s)}{R \sin(\pi f / F_s)} \right\rvert$$

The zeros are in a very useful place. After downsampling to 12 kHz, the frequencies that fold
onto 0 Hz are exactly 12 kHz and 24 kHz, and those are the ones this filter removes completely.

## 2. Turn it into an integrator and a comb

Adding four samples is cheap. Adding 64 is not, and here is the trick that fixes it. Keep a
**running total** of everything seen so far. This is the **integrator**:

$$s[n] = s[n-1] + x[n]$$

The sum of the last four samples is the total now, minus the total four samples ago. This is the
**comb**:

$$v[n] = s[n] - s[n-4]$$

It works like an electricity meter. To know how much you used this month, you do not add up every
hour. You subtract last month's reading from today's.

So the filter needs one addition and one subtraction, **whatever the value of $R$**.

### Move the comb after the downsampler

We only keep one output in four. A delay of 4 samples before the downsampler is the same as a
delay of 1 sample after it, so the comb can move to the slow side:

$$w[m] = s[4m], \qquad y[m] = w[m] - w[m-1]$$

This is one of the **Noble identities**. The comb now runs four times less often, and it
remembers one value instead of four.

![From moving sum to CIC](images/cic/fig02_integrator_comb.svg "Three ways to write the same filter. All three give identical outputs. The last one is the CIC structure.")

The rest of the post repeats this block: $K$ integrators at the fast rate, the downsampler, then
$K$ combs at the slow rate.

![CIC1 to CIC4](images/cic/fig03_stages.svg "One more stage means one more integrator before the downsampler and one more comb after it.")

To follow the numbers, we feed every version the same simple input: a constant,
$x = [1, 1, 1, 1, \ldots]$, starting from zero.

## 3. CIC1: one stage

The structure is integrator → ↓4 → comb.

| Step | m = 0 | 1 | 2 | 3 | 4 | 5 |
| --- | --- | --- | --- | --- | --- | --- |
| Integrator, one value kept in 4 | 1 | 5 | 9 | 13 | 17 | 21 |
| Comb 1 = **output** | 1 | **4** | 4 | 4 | 4 | 4 |

The integrator climbs forever, but the comb only looks at differences, so the output settles
at 4. That is the gain, $R^1$.

- **Equivalent FIR taps:** 1, 1, 1, 1
- **Droop at 5 kHz:** −2.48 dB
- **Worst alias rejection for a 0–5 kHz band:** 5.26 dB

An alias reduced by only 5 dB is still more than half its original amplitude. One stage is not
enough.

## 4. CIC2: two stages

The structure is two integrators → ↓4 → two combs. The second integrator adds up the output of
the first.

| Step | m = 0 | 1 | 2 | 3 | 4 | 5 |
| --- | --- | --- | --- | --- | --- | --- |
| Integrator 2, one value kept in 4 | 1 | 15 | 45 | 91 | 153 | 231 |
| Comb 1 | 1 | 14 | 30 | 46 | 62 | 78 |
| Comb 2 = **output** | 1 | 13 | **16** | 16 | 16 | 16 |

The output settles at $R^2 = 16$. Two moving sums in a row give a triangle:

- **Equivalent FIR taps:** 1, 2, 3, 4, 3, 2, 1 (they sum to 16)
- **Droop at 5 kHz:** −4.97 dB
- **Worst alias rejection for a 0–5 kHz band:** 10.51 dB

Both values, in decibels, are exactly twice those of CIC1. This is the general rule: stages in a
row multiply their gains, so their decibels add.

$$\lvert H_K(f) \rvert = \left\lvert \frac{\sin(\pi R f / F_s)}{R \sin(\pi f / F_s)} \right\rvert^{K}$$

## 5. CIC3: three stages

| Step | m = 0 | 1 | 2 | 3 | 4 | 5 |
| --- | --- | --- | --- | --- | --- | --- |
| Integrator 3, one value kept in 4 | 1 | 35 | 165 | 455 | 969 | 1771 |
| Comb 1 | 1 | 34 | 130 | 290 | 514 | 802 |
| Comb 2 | 1 | 33 | 96 | 160 | 224 | 288 |
| Comb 3 = **output** | 1 | 32 | 63 | **64** | 64 | 64 |

The output settles at $R^3 = 64$, and the taps start to look like a bell:

- **Equivalent FIR taps:** 1, 3, 6, 10, 12, 12, 10, 6, 3, 1
- **Droop at 5 kHz:** −7.45 dB
- **Worst alias rejection for a 0–5 kHz band:** 15.77 dB

## 6. CIC4: four stages

| Step | m = 0 | 1 | 2 | 3 | 4 | 5 |
| --- | --- | --- | --- | --- | --- | --- |
| Integrator 4, one value kept in 4 | 1 | 70 | 495 | 1820 | 4845 | 10626 |
| Comb 1 | 1 | 69 | 425 | 1325 | 3025 | 5781 |
| Comb 2 | 1 | 68 | 356 | 900 | 1700 | 2756 |
| Comb 3 | 1 | 67 | 288 | 544 | 800 | 1056 |
| Comb 4 = **output** | 1 | 66 | 221 | **256** | 256 | 256 |

The output settles at $R^4 = 256$:

- **Equivalent FIR taps:** 1, 4, 10, 20, 31, 40, 44, 40, 31, 20, 10, 4, 1
- **Droop at 5 kHz:** −9.94 dB
- **Worst alias rejection for a 0–5 kHz band:** 21.03 dB

![Equivalent taps of CIC1 to CIC4](images/cic/fig04_impulse.svg "The same filters written as FIR taps, divided by their gain. Each stage is one more moving sum, and the shape becomes smoother.")

## 7. What a stage buys, and what it costs

![Frequency responses of CIC1 to CIC4](images/cic/fig05_responses.svg "Blue: the band we want. Orange: the frequencies that fold onto it after downsampling. More stages push the orange zones down, and pull the edge of the blue zone down too.")

Each stage improves one thing and damages another:

- **Alias rejection gets better.** The zeros at 12 and 24 kHz become wider and deeper.
- **Droop gets worse.** The passband was never flat, and each stage bends it more.

![Droop and alias rejection](images/cic/fig06_tradeoff.svg "Left: the loss inside the band. Right: the worst alias, depending on how wide the band is.")

The right panel holds the key to using a CIC well. Rejection is excellent **close to the zeros**
and poor far from them. If the signal only occupies 0–500 Hz, CIC4 rejects its aliases by
105.7 dB. If it occupies 0–5 kHz, only 21 dB is left.

```{important} The rule to remember
A CIC works well when the signal band is **narrow compared with the output sample rate**. Our
band fills 5 of the 6 kHz available, which is close to the worst case.
```

## 8. Bit growth and overflow

The gain is $R^K$, so the output is a bigger number than the input and needs more bits:

$$B_{\text{out}} = B_{\text{in}} + K \log_2 R$$

For $R = 4$, each stage adds 2 bits. With 16-bit input:

| Filter | Gain | Extra bits | Register width |
| --- | --- | --- | --- |
| CIC1 | 4 | 2 | 18 |
| CIC2 | 16 | 4 | 20 |
| CIC3 | 64 | 6 | 22 |
| CIC4 | 256 | 8 | 24 |

If $K \log_2 R$ is not an integer, round it up.

But we saw that the integrators climb **forever**. Will they not overflow any register? Yes, they
will, and it does not matter.

![Integrator overflow is harmless](images/cic/fig07_overflow.svg "CIC4 with a constant 16-bit input of 10,000. The last 24-bit integrator overflows all the time, and the output is still exactly right.")

Think of a clock. From 11 to 2 is three hours, even though 2 is smaller than 11, because the
clock wraps around. The comb subtracts two readings in the same way. As long as the **true
output** fits in the register, the wraps cancel exactly.

```{warning} Two conditions
- Use **wraparound** arithmetic (normal two's complement). Saturating arithmetic breaks the
  filter, because a clipped total can never be corrected.
- Give **every** integrator and comb enough bits: 24 here. With 23 bits, my test on random 16-bit
  input already fails.

In C, use unsigned integers for the additions. Overflow of signed integers is undefined
behaviour.
```

## 9. Python example

This builds CIC1 to CIC4 with wrapping integer registers, and compares each one with its
equivalent FIR filter. They must match **exactly**, not approximately.

```python
import numpy as np

FS_HZ = 48_000
R = 4
BITS_IN = 16


def wrap(v, bits):
    """Two's-complement wraparound to the given register width."""
    half = 1 << (bits - 1)
    return (v + half) % (1 << bits) - half


def cic_decimate(x, R, K, bits):
    """K integrators, keep one sample in R, K combs. Zero initial state."""
    v = np.asarray(x, dtype=np.int64)
    for _ in range(K):                       # integrators, fast rate
        v = wrap(np.cumsum(v), bits)
    v = v[::R]                               # downsample
    for _ in range(K):                       # combs, slow rate
        v = wrap(np.diff(v, prepend=0), bits)
    return v


def equivalent_fir(R, K):
    """K moving sums of length R, convolved together."""
    h = np.array([1], dtype=np.int64)
    for _ in range(K):
        h = np.convolve(h, np.ones(R, dtype=np.int64))
    return h


def gain_db(f_hz, R, K):
    """Gain relative to 0 Hz, for f_hz strictly between the zeros."""
    a = np.pi * np.asarray(f_hz) / FS_HZ
    return 20 * K * np.log10(np.abs(np.sin(R * a) / (R * np.sin(a))))


rng = np.random.default_rng(0)
x = rng.integers(-2**15, 2**15, 4000)        # random 16-bit input

for K in range(1, 5):
    h = equivalent_fir(R, K)
    bits = BITS_IN + int(np.ceil(K * np.log2(R)))
    y_fir = np.convolve(x, h)[:len(x)][::R]
    y_cic = cic_decimate(x, R, K, bits)
    np.testing.assert_array_equal(y_cic, y_fir)

    step = cic_decimate(np.ones(24, dtype=np.int64), R, K, bits)
    print(f"CIC{K}: {bits} bits, taps {h.tolist()}")
    print(f"      constant input -> {step.tolist()}")
    # For a 0-5 kHz band, the worst alias comes from 12 - 5 = 7 kHz.
    print(f"      droop at 5 kHz {gain_db(5_000, R, K):.2f} dB, "
          f"worst alias rejection {-gain_db(7_000, R, K):.2f} dB")

# One bit less is not enough.
print("CIC4 with 23 bits still correct?",
      np.array_equal(cic_decimate(x, R, 4, 23), y_fir))
```

It prints:

```text
CIC1: 18 bits, taps [1, 1, 1, 1]
      constant input -> [1, 4, 4, 4, 4, 4]
      droop at 5 kHz -2.48 dB, worst alias rejection 5.26 dB
CIC2: 20 bits, taps [1, 2, 3, 4, 3, 2, 1]
      constant input -> [1, 13, 16, 16, 16, 16]
      droop at 5 kHz -4.97 dB, worst alias rejection 10.51 dB
CIC3: 22 bits, taps [1, 3, 6, 10, 12, 12, 10, 6, 3, 1]
      constant input -> [1, 32, 63, 64, 64, 64]
      droop at 5 kHz -7.45 dB, worst alias rejection 15.77 dB
CIC4: 24 bits, taps [1, 4, 10, 20, 31, 40, 44, 40, 31, 20, 10, 4, 1]
      constant input -> [1, 66, 221, 256, 256, 256]
      droop at 5 kHz -9.94 dB, worst alias rejection 21.03 dB
CIC4 with 23 bits still correct? False
```

## 10. Comparison: CIC4 against the polyphase FIR

First, the same job for both: 48 kHz to 12 kHz, keeping 0–5 kHz.

![CIC4 and polyphase FIR responses](images/cic/fig08_cic4_vs_fir.svg "The FIR is flat to 5 kHz and below −60 dB from 6 kHz. The CIC bends early and falls slowly.")

| | CIC4 | Polyphase Kaiser FIR |
| --- | --- | --- |
| Loss at 5 kHz | 9.94 dB | less than 0.009 dB |
| Worst alias rejection, 0–5 kHz band | 21 dB | at least 60 dB |
| An 8 kHz tone is reduced by | 29 dB | 88 dB |
| Meets the 60 dB requirement | **no** | **yes** |
| Multiplications per input sample | **0** | 46.75 |
| Additions per input sample | **5** | 46.5 |
| Stored coefficients | **0** | 187 (94 using symmetry) |
| Memory for samples | **8 registers** | 187 samples |
| Delay | **0.125 ms** | 1.9375 ms |
| Phase | linear | linear |
| Can you shape the response? | only through $R$ and $K$ | freely |
| Cost when the factor grows | almost constant | more taps |

The 5 additions come from 4 integrators running on every sample, plus 4 combs running on one
sample in four. The FIR count computes only the kept outputs.

For **this** job the answer is clear: even CIC4 cannot do it, and the polyphase FIR can. The CIC is
far cheaper, but it is cheap at a different job.

### Where the CIC wins

Now start from 3.072 MHz, a typical digital microphone clock, and go down to the same 12 kHz. The
total factor is 256.

A single Kaiser FIR with the same 5–6 kHz transition needs an estimated order of about **11,127**,
because the transition is now tiny compared with the sample rate. Instead, use both filters, each
where it is strong:

![Two-stage chain](images/cic/fig09_chain.svg "The CIC does the large, fast reduction. The polyphase FIR does the precise work at a low rate.")

| | One big FIR | CIC4 + polyphase FIR |
| --- | --- | --- |
| Taps | about 11,128 | 181 |
| Multiplications per second | about 134 million | **2.2 million** |
| CIC additions per second | none | 12.5 million |

That is about 60 times fewer multiplications. And the CIC now does its job well: its output rate
is 48 kHz, so a 6 kHz band is narrow in comparison. It rejects everything that folds onto
0–6 kHz by at least **68.5 dB**.

```{warning} Correct the droop
The CIC still loses **0.62 dB** at 5 kHz. That is small, but far outside the ±0.0087 dB we asked
for. The usual solution is to give the FIR the opposite curve, so that the two cancel. I designed
such a FIR for this chain: with 181 taps, the CIC and the FIR **together** pass both requirements
(passband error 0.00097, attenuation 60.04 dB).

Plan the word length too. With $R = 64$ and $K = 4$, bit growth is $4 \times 6 = 24$ bits, so a
16-bit input needs 40-bit registers.
```

### Which one should I use?

| Situation | Choice |
| --- | --- |
| Large factor, very high input rate | CIC first |
| No hardware multiplier, or a very small chip | CIC |
| Flat passband and a sharp cutoff | Polyphase FIR |
| Small factor such as 2 or 4, wide signal | Polyphase FIR |
| Large factor **and** a sharp cutoff | CIC, then polyphase FIR |

## 11. Summary

| Filter | Equivalent taps | Gain | Extra bits | Droop at 5 kHz | Alias rejection, 0–5 kHz | Additions per input |
| --- | --- | --- | --- | --- | --- | --- |
| CIC1 | 4 | 4 | 2 | −2.48 dB | 5.26 dB | 1.25 |
| CIC2 | 7 | 16 | 4 | −4.97 dB | 10.51 dB | 2.5 |
| CIC3 | 10 | 64 | 6 | −7.45 dB | 15.77 dB | 3.75 |
| CIC4 | 13 | 256 | 8 | −9.94 dB | 21.03 dB | 5 |

- A CIC is a chain of moving sums, computed with running totals and differences.
- Each stage adds the same amount of alias rejection **and** of droop, in decibels.
- Integrator overflow is harmless, if the registers wrap and are wide enough.
- The CIC and the polyphase FIR are partners more than rivals: the CIC goes first to reduce the
  rate cheaply, and the polyphase FIR finishes with precision.

```{seealso} Read the first part
[Polyphase FIR downsampling, explained from scratch](post.html?p=polyphase-fir-explained) designs
the FIR filter used in this comparison, step by step.
```
