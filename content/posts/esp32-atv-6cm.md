---
title: "ESP32-ATV with the ESP32-C5: One Board for 13 and 6 cm, RX and TX"
date: 2026-12-15T06:00:00+01:00
draft: false
tags: [ESP32-ATV, DATV, ESP32, ESP32-C5, 6cm, 13cm]
series: [ESP32-ATV]
thumbnail: img/esp32-atv/thumb-6cm.png
share_img: /img/esp32-atv/atvrx-6cm.png
---

The **ESP32-C5** is the only Espressif chip with a 5 GHz radio, and it has 2.4 GHz too. On a **Waveshare ESP32-C5-Zero**
it becomes a DVB-S2 **transmitter and receiver for 13 cm and 6 cm** in one tiny board, with no other RF hardware. This
part of the series is about this (still experimental) branch of ESP32-ATV.

<!--more-->

{{< callout warning "Licence needed for transmitting" >}}
The C5 transmits on 13 cm (2.3–2.45 GHz) and 6 cm (5.65–5.85 GHz). The IARU Region 1 ATV segment on 6 cm is 5700–5720 MHz, and Wi-Fi sits just below it (EU channel 140 ends at 5710 MHz).
**Transmitting requires an amateur radio licence.** Use your own callsign, within your national rules.
{{< /callout >}}

![6 cm: the TX presets for the ESP32-C5 and reception of the C5 beacon on 5715 MHz](/img/esp32-atv/atvrx-6cm.png)

## One board, both directions

With the **transceiver** firmware, one C5 does both jobs. The app's RX and TX screens use the same board, and you switch
between them without replugging. One USB port answers both the transmitter's text commands (like the C3) and the
receiver's binary protocol (like the S3). Because of that, the app and the PC tools drive it without any changes.

Frequencies: **2300–2450 MHz** and **5650–5900 MHz**. The defaults are 2345.000 and **5715.000 MHz**. 5715 MHz sits
above EU Wi-Fi channel 140 and is not a multiple of 20 MHz or of the C5's 48 MHz crystal.

## Not only 6 cm: the C5 works just as well on 13 cm

The C5 isn't just a 6 cm board. **It works on 13 cm just as well**, with the same firmware and the same app. Pick a
2345 MHz preset instead of 5715 MHz, and that's all. On the bench, two C5s on 2345 MHz decoded every symbol rate from
40k to 250k QPSK, and 250k 8PSK, without a single TS error. The QSO with the IZ7PDX parrot (below) was made on 13 cm too.

So **one small board covers both bands, for both receiving and transmitting**. If you're just starting with DATV, the
C5-Zero is the simplest way in. Two of them give you a complete 13 cm *and* 6 cm link, and you don't need the C3 + S3 pair
at all. The XIAO boards still have their place: the S3 receives up to 400 kS/s (the C5 up to 250 kS/s), and the C3 has a
PA enable output.

## Quick start

1. **Firmware:** connect the C5 through OTG, open menu ⋮ → **Firmware**, and choose *transceiver (RX + TX)*. The
   [web flasher](https://ok1cdj.github.io/ESP32-ATV/flasher/) works too.
2. **Receive:** **RX**, a preset (e.g. *5715.000 Beacon 250k QPSK 3/4*), **Start**. Up to 250 kS/s.
3. **Transmit live:** **TX**, frequency, symbol rate, QPSK or 8PSK, callsign, picture and sound, **Start TX**.
4. **Stored beacon:** *Save as beacon*. The C5 then transmits the loop after every power-up, as the C3 does.

The LED tells you what's going on: dim blue means waiting, green means receiving and red means transmitting. If it's dark,
the board is in the ROM loader (press RESET).

## How the transmitter works

The transmit path follows [esp32-C5-sdr-tx](https://github.com/fedaykinofdune/esp32-C5-sdr-tx). The vendor CW tone
function tunes the radio to any MHz and turns the transmit chain on. The tone is then stopped, and the DAC takes the
**TX DC register**. The CPU writes the I/Q samples into that register, paced on the cycle counter with interrupts
masked. The RRC modulator tables and the fractional sample clock are our own GPL-3 code.

QPSK runs at 16 samples per symbol at any rate from 2 to 333 kBd. 8PSK goes up to 300 kBd. In the phone's live TX tests,
40k and 66.7k QPSK with sound and 250k 8PSK with camera and microphone all ran for 3 minutes with the screen off, without
a single TS error.

## How the receiver works

The C5 has no raw-sample dump like the S3. Instead, the firmware reads the radio's **IQ estimator**: running sums of the
10-bit ADC at 80 MHz. The difference of two reads is a boxcar filter over the samples in between. The firmware reads it on a
fixed clock at twice the output rate, decimates by 2 with a halfband FIR, and sends 4-bit I/Q (cs4) in the S3's packet
format:

| Output | Reads/s | Max symbol rate |
|---|---|---|
| 250 ksps | 500 k | 148 kBd |
| 333 ksps | 667 k | 197 kBd |
| 400 ksps | 800 k | 250 kBd |

500 ksps is too much for the CPU, and 8-bit samples are too much for the USB, so 250 kBd is the limit for now.

## Tested on the bench (14 November 2026)

| Test | Result |
|---|---|
| C5 → C5, 2345 MHz, 40k–250k QPSK, 250k 8PSK 2/3 | all decoded, 0 TS errors |
| C5 → C5, 5715 MHz, 40k / 125k / 250k QPSK, 125k / 250k 8PSK | all decoded, 0 TS errors |
| one transceiver, TX → RX and RX → TX without a reset | all decoded |

### A QSO with the IZ7PDX parrot, from one board

The best test was a **QSO with the IZ7PDX DATV parrot** (ESP32-S3-CAM, QRZ OK1KCI, 2345 MHz) using **a single C5**. I
transmitted the call in the parrot's listening pause, then switched the same board to receive its reply. The parrot
decoded my call with a MER of 15.7 dB, and its 30-second reply came back with **6168 TS packets and 0 errors**. Later the
same worked from the phone.

![The parrot's reply at 250 kS/s, received on the C5 that sent the call](/img/esp32-atv/2026-11-14_parrot_reply_250k.png)

It worked from 40 to 250 kS/s. Two lessons:

- **The parrot answers with the call's symbol rate and frame size.** If you call with short frames, set the receiver to
  short frames too.
- At **125 kS/s, call with short frames**. With normal frames, the parrot's 2-second capture holds only about 7 frames, so
  it failed to decode.

## Known limits

- **The output power has not been measured yet.** Over the air, a tinySA near the board showed roughly −8 dBm, with the LO
  leakage at 39 dBc and the image at 42 dBc. That's only a rough indication.
- **The crystal warms up**: about +100 kHz on 6 cm within a few minutes of a cold start. Two boards differ by up to
  ~150 kHz at 5.7 GHz, so the app searches ±300 kHz.
- **The receiver overloads at short range.** On a desk, start with low gain. An AGC is planned.
- The carrier leakage trim for the C5 is set from a PC (`tx/c5_dccal.py`). The phone can't do it yet.
- There's no PA output on the C5.

## Links

- C5 guide: [English](https://github.com/ok1cdj/ESP32-ATV/blob/master/docs/6cm-c5.en.md)
- Test report: [2026-11-14](https://github.com/ok1cdj/ESP32-ATV/blob/master/docs/2026-11-14-c5-transceiver.en.md)
- APK and firmware: [Releases](https://github.com/ok1cdj/ESP32-ATV/releases) · [web flasher](https://ok1cdj.github.io/ESP32-ATV/flasher/)

Next week: **under the hood**. We'll look at short frames, why leandvb locked on the wrong thing, and how to null a
carrier leak.

{{< series >}}
