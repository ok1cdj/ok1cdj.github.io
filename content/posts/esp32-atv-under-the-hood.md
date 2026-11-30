---
title: "ESP32-ATV Under the Hood: Short Frames, a False Lock and a Leaky Carrier"
date: 2026-12-22T06:00:00+01:00
draft: false
tags: [ESP32-ATV, DATV, DVB-S2, leandvb, 13cm]
series: [ESP32-ATV]
thumbnail: img/esp32-atv/thumb-under-the-hood.png
share_img: /img/esp32-atv/atvrx-6cm.png
---

The previous parts were about *using* ESP32-ATV. This one is for those who like to know *why*. When you push DVB-S2 down
to 40 kS/s on boards without a TCXO, some odd problems show up. Here are three of them, and how they were solved.

<!--more-->

## 1. Why the first picture took a minute: short frames

The receiver decodes LDPC with [ldpc_tool](https://github.com/Blockstream/LDPC), which works on **batches of 32 frames**.
A normal DVB-S2 frame (64800 bits) is long, and at low symbol rates a batch takes a long time to fill:

| Symbol rate | Normal frame | Batch of 32 | Short frame | Batch of 32 |
|---|---|---|---|---|
| 40 kS/s | 0.83 s | 27 s | 0.21 s | 6.7 s |
| 50 kS/s | 0.67 s | 21 s | 0.17 s | 5.4 s |
| 66.7 kS/s | 0.50 s | 16 s | 0.13 s | 4.0 s |

**Short frames** (16200 bits) are 4× shorter, so the batch fills 4× sooner. In practice it's even better than the table
suggests, because the first, partial batch of normal frames is usually lost. On the bench, the first picture came after
**8–9 s with short frames, against 30–60 s with normal ones**.

The price is about 13 % less useful bit rate (the beacon puts whole TS packets into each frame). There is also, in theory,
a few tenths of a dB of coding gain. The simulation found the same threshold for both (Es/N0 ≈ 4.5 dB for QPSK 3/4).
Above the threshold, short frames held steady, while normal ones swung: losing one batch costs 27 s of signal at 40 kS/s.

**Rule of thumb:** below 100 kS/s, use short frames.

## 2. The false first lock in leandvb

On the bench, normal frames had another problem: leandvb's **first lock was false nearly every time**. The demodulator
reported a lock with a MER of −11 to −15 dB, several kHz off. Then it took 30–50 s to find the right signal, or it never
did. With short frames, this never happened.

I first blamed the carrier frequency estimate, and `--fastlock` helped a little. The real cause was in leandvb's
PLHEADER search (`s2_frame_receiver`):

- The search looked at a window of **13050 symbols**. A normal QPSK frame has 33282, so the window covered only 39 % of
  it. Often there was **no PLHEADER in the window at all**, and the best correlation was somewhere in the data. leandvb
  locked on that. A short frame (8370 symbols) always fits, so short frames were never affected.
- A related bug: **QPSK 3/5 and 5/6 with normal frames never decoded**, even from a clean signal. A rotation of about 180°
  across the PLHEADER turned the code into one that differs only in its second half (3/5 was read as 1/2, and 5/6 as 4/5).
  The frequency fit on that wrong header left the carrier off by whole cycles between pilots. The pilots lined up, but the
  data in between rotated.

The fix ([patch in ESP32-DATV-RX](https://github.com/ok1cdj/ESP32-DATV-RX)) has three parts:

1. The PLHEADER search covers the longest frame.
2. On the first frame, every allowed PLSCODE gets its own frequency / phase fit, and the best MER wins.
3. It doesn't lock on a header more than 6 dB below the Es/N0 its MODCOD needs.

Results: in simulation, **24 of 24 runs locked right** (10 of 12 had been false before). On the bench, a 40 kS/s
normal-frame beacon gave its first picture in ~32 s every time, with one lock per run. QPSK 3/5 and 5/6 decode now.
Our own DVB-S2 encoder had been right all along: leansdr's own transmitter failed the same way.

## 3. The leaky carrier of the ESP32-C3

The C3 leaks its carrier: a tone in the middle of the DVB-S2 signal at about **−34 dBc**, which limits reception at low
levels. The firmware can add a DC correction (I, Q in DAC codes) to the baseband, and the right value nulls the tone. To
find that value, you need a receiver, and the XIAO ESP32-S3 does the job.

The new method (`BDC TEST`) makes the C3 transmit **the leakage alone**, with no modulation. The S3 measures the tone with
a Goertzel filter. A search fits a bowl-shaped model to the measurements (in dB, Levenberg–Marquardt) and homes in on the
null. One calibration takes **10–25 s** (the old method took 1.5–2 minutes) and typically takes off **22 dB**, down to
about −57 dBc.

The interesting finding was what the leakage depends on:

- **Not frequency:** between 2320 and 2430 MHz, the null moved by only 0.3–0.4 codes.
- **The start of the chip:** the PHY calibrates its own TX DC at every boot. Our correction only removes what that
  leaves, and the null **moves by ~2 codes between boots**. A stored value is worth only ~9 dB.

So the app calibrates with both boards on a USB hub **just before transmitting**. Android doesn't reset the C3 when it
opens the port, so the calibration holds as long as the C3 stays powered.

### A bonus: the S3's own spur

While hunting the tone, the meter once locked onto a line that wasn't the C3's. It was the S3's own **PLL spur on
multiples of 20 MHz**: 28.5 dB above the noise at 2320 MHz and 12 dB at 2340 MHz, inside the beacon's signal. That's why
ESP32-ATV moved from 2340 to **2345.000 MHz**.

## Details

All the measurements, simulation scripts and numbers are in the repository:

- [Short frames](https://github.com/ok1cdj/ESP32-ATV/blob/master/docs/2026-10-15-short-frames.en.md)
- [leandvb acquisition](https://github.com/ok1cdj/ESP32-ATV/blob/master/docs/2026-10-19-leandvb-acquisition.en.md)
- [LO calibration](https://github.com/ok1cdj/ESP32-ATV/blob/master/docs/2026-10-16-lo-calibration.en.md)

Next in the series, once the measurements are finished: **how clean are these modules?** Spurs, levels and a comparison of the
XIAO and the C5 on a spectrum analyser.

{{< series >}}
