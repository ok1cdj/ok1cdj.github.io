---
title: "A $15 FM Broadcast Notch Filter from AliExpress, Measured"
date: 2026-12-12T12:00:00+01:00
draft: false
tags: [Filter, FM, SDR, Measurement, AliExpress]
thumbnail: img/fm-notch/thumb.jpg
share_img: /img/fm-notch/wide.png
---

If you run an RTL-SDR or another wideband SDR on a real antenna, you have probably met them: strong FM broadcast
stations that overload the front end and fill the spectrum with spurs and intermod products far away from 88–108 MHz.
The usual cure is an FM band-stop (notch) filter in front of the receiver. AliExpress is full of them. They usually come
with no data at all, so I bought one for about **15 USD** and measured it.

<!--more-->

## The filter

The listing is called "88-108MHz BANDSTOP, Broadcast FM reject filter". It is a small aluminium box with two SMA female
connectors. Neither connector is marked as input or output. The measurement below shows that it doesn't matter: the
filter is symmetric, and both directions measure the same.

![The filter: an aluminium box with two SMA female connectors](/img/fm-notch/filter.jpg)

{{< callout info "Receive only" >}}
This filter is meant for **receiving**: it goes between the antenna and the SDR. It isn't made to carry transmit power,
so don't put it in a transmitter path.
{{< /callout >}}

## How it was measured

- **LiteVNA 64**, SOLT calibration at the ends of the test cables (with an SMA F-F barrel). The filter was then
  connected directly to the cables. A thru check after calibration read 0.00–0.01 dB.
- Two sweeps: a **wide** one (30–500 MHz, 941 points, averaging 16) for the overall shape and the amateur bands, and
  a **narrow** one (80–116 MHz, 721 points, averaging 32) for the depth of the notch.
- **Instrument floor:** I also measured S21 with both ports terminated in 50 Ω loads. It came out around −92 dB.
  Anything deeper than that is the noise of the VNA, not the filter, so deep values are given as "≥".
- Every band value is the **worst point in the band**. For the FM band this means the smallest rejection anywhere
  between 87.5 and 108 MHz.
- Finally, a **real-world check** with a tinySA Ultra+ on an antenna, with and without the filter.

## Results

![S21 and S11 from 30 to 500 MHz](/img/fm-notch/wide.png)

The wide sweep shows the whole picture. The notch is deep and wide, and the filter is almost transparent below and above
it. The return loss (S11) stays at about −13 dB or better in all the amateur bands I care about.

![Zoom on the FM band, with the instrument floor](/img/fm-notch/fm-zoom.png)

In the FM band, the rejection never drops below **53.5 dB**. The worst point is around 94 MHz. Towards the upper end of
the band and just above it, the notch goes down to the instrument floor.

| Parameter | Measured |
|---|---|
| FM rejection, 87.5–108 MHz (worst point) | **≥ 53.5 dB** (at 94.2 MHz) |
| Deepest point | below the instrument floor (−92 dB), around 110 MHz |
| −30 dB stop band | 79–118 MHz |
| −3 dB points | 70.5 and 135 MHz |
| Insertion loss, 6 m (50–52 MHz) | 0.72 dB |
| Insertion loss, 2 m (144–146 MHz) | **1.93 dB** (at 144 MHz) |
| Insertion loss, 70 cm (430–440 MHz) | 0.66 dB |
| S11 / S22 in 6 m, 2 m, 70 cm | ≤ −13.4 dB |
| Direction A→B vs. B→A | same (54.6 / 54.6 dB at 95 MHz) |

The only weak spot is **2 m**. The upper skirt of the notch is wide and still costs almost 2 dB at 144 MHz.

## On a real antenna

Numbers from a VNA are nice, but what does it do on an antenna? I connected an antenna to a tinySA Ultra+ (RBW
30 kHz, max hold) and swept 85–110 MHz, first without the filter and then with it.

![FM band on an antenna, without and with the filter](/img/fm-notch/antenna.png)

The strongest local stations, at −61 to −66 dBm, dropped by **40–44 dB**, right into the noise floor of the analyzer.
With the filter in place, nothing of the FM band is left to see. The drop is smaller than the 53+ dB from the VNA only
because the stations simply vanish into the tinySA's noise.

## Verdict

For about 15 USD this is a good filter, and it does exactly what an SDR user needs:

- more than 53 dB of rejection over the whole FM broadcast band,
- low loss and a good match on 6 m and 70 cm,
- a symmetric design, so you can't connect it the wrong way round.

The only catch is **2 m**: about 2 dB of loss at 144 MHz. With a wideband SDR this hardly matters, because the overload
from FM stations hurts much more than 2 dB. If you do weak-signal work on 2 m, put the filter **after** a good LNA,
not in front of it, or the 2 dB goes straight into your noise figure.

## Download

The measured data in Touchstone format, if you want to use the filter in a simulation (forward only, so S12 and S22 are
zero):

- [fm-notch-30-500MHz.s2p](/img/fm-notch/fm-notch-30-500MHz.s2p), the wide sweep
- [fm-notch-80-116MHz.s2p](/img/fm-notch/fm-notch-80-116MHz.s2p), the FM band zoom
