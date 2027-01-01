---
title: "SOFT TNC: APRS and Packet Radio on a Baofeng UV-5R Mini"
date: 2027-01-01T13:44:00+01:00
draft: false
tags: [Baofeng, UV-5R Mini, APRS, Packet Radio, KISS, Open Source]
thumbnail: img/uv5r-mini-soft-tnc/thumb.jpg
share_img: /img/uv5r-mini-soft-tnc/wide.jpg
---

For packet radio you normally need a radio, a TNC or a sound interface, and a cable between them. The Baofeng UV-5R Mini
has Bluetooth and a processor of its own, so why not put the TNC inside? **SOFT TNC** is an app that does exactly that: it
turns the radio into a KISS TNC for APRS and packet, 1200 Bd, and it both receives and transmits. Nothing to solder, the
radio stays closed.

<!--more-->

![SOFT TNC on the radio outdoors, with packets received on 144.800 MHz](/img/uv5r-mini-soft-tnc/on-the-air.jpg)

{{< callout info "This is a beta" >}}
I have tried it on two radios, both of the NRFB kind. It needs the **Open UV-5R Mini** firmware or its **SQ3A Edition**;
the factory firmware can't run apps. My [firmware overview](/posts/uv5r-mini-firmware/) explains the options and the risks.
{{< /callout >}}

## Why another TNC

There were already APRS apps for this radio. They use the FSK modem built into the radio chip, which wasn't made for
AX.25, and on my bench it showed. SOFT TNC takes a different route: it reads the received audio inside the processor and
**decodes it in software**, the way a sound card modem does on a PC.

To compare versions I use a set of 64 test packets, sent by an IC-705 into a dummy load. They imitate eight kinds of
station: clean, noisy, quiet, long, with a clock 1.5 % off, and so on.

| App and firmware | Received |
|---|---|
| SOFT TNC 0.94, SQ3A Edition 2.4.0 (two runs) | **55 and 56 of 64** |
| SOFT TNC 0.94, Open UV-5R Mini 1.0.29b | **55 of 64** |
| SOFT TNC 0.93, Open UV-5R Mini 1.0.28 | **61 of 64** |
| SOFT TNC 0.93, SQ3A Edition 2.2.9b (two runs) | **52 and 60 of 64** |
| TNC BLE 0.6 (the chip's modem) | 0 of 5 |
| APRS app of SQ3A Edition 2.2.9b (the chip's modem) | 0 of 10 |

Take the last two rows with a grain of salt. They were short tests with plain packets, on my radio, and other people get
better results: the author of TNC BLE reports
[about 6 of 10](https://github.com/MegaTheLEGEND/Open-UV5R-Mini/issues/164). Single runs also differ by a few packets, so
the numbers for 0.93 and 0.94 don't prove that one is better than the other.

## On the air

A dummy load is one thing, a real channel another. On 29 December I took the radio outside, tuned to 144.800 MHz:

- **116 packets in 20 minutes**, from 34 call signs, direct and through digipeaters. I don't know how many it missed.
- My **position** went out and came back through a digipeater four seconds later.
- A **message** to the WXNOW service was acknowledged, and its answer arrived.

Transmitting was harder. Only 2 of my 17 transmissions came back from a digipeater, and two other messages got no
acknowledgement. It was a weak spot, and this is a handheld with a rubber antenna. Don't expect miracles.

That was version 0.93. The current one is 0.94.

## The web app

You don't have to install anything on the phone or the computer. Open
[uv5r-tnc.ok1cdj.com](https://uv5r-tnc.ok1cdj.com/) in **Chrome** on Android or on a computer and connect to the radio over
Bluetooth, without pairing. You get:

- **APRS:** your position, messages with acknowledgement and up to four attempts, and the list of stations heard, also
  on a map,
- a **packet terminal** for connecting to a BBS or a node,
- a log of **all the traffic**, which you can save to a file.

![The packet terminal connected to a test BBS through the radio](/img/uv5r-mini-soft-tnc/terminal.png)

This is a real connection through the radio (with the older version 0.91), to a small test BBS that I run on a PC with an
IC-705. I haven't tried the terminal with a real BBS yet.

## Getting started

1. **Install the app** from the Apps page of your firmware:
   [Open UV-5R Mini](https://megathelegend.github.io/Open-UV5R-Mini/remote.html#apps) (search for `SOFT TNC`) or
   [SQ3A Edition](https://uv5r.sq3a.pl/remote.html?add=ok1cdj/UV-5R-Mini-TNC#apps) (press Add, then install it).
2. **Open it on the radio.** It is under **BLUETOOTH** in the menu, not under APPS. It starts on 144.800 MHz; **UP** and
   **DOWN** switch to the VFO or to a frequency you type in. **V/M** turns its Bluetooth on.
3. **Open the web app** and connect to `UV5R TNC`. On Linux, first enable
   `chrome://flags/#enable-experimental-web-platform-features`.

Receiving works straight away. **To transmit, press 0 on the radio**, every time you open the app. It is a deliberate
safety lock: the connection has no pairing, so without it anybody nearby could transmit with your radio. If a packet
doesn't go out, the web app tells you why.

{{< callout info "Your position is public" >}}
Nothing is sent until you press Transmit. After that, your position goes out with your call sign, and APRS gateways pass
it on to the internet.
{{< /callout >}}

## With other programs

SOFT TNC speaks standard **KISS**, so you aren't tied to my web app:

- **Bluetooth:** it uses the same BLE KISS service as other TNCs. Packet Commander on an iPad receives through it. Other
  programs that know the service should work, but I haven't tried them.
- **Programming cable:** the radio is a serial KISS TNC at 115200 Bd, 8N1, KISS port 0. For transmitting, switch the app
  to the VFO. So far I have tested this only with my own scripts on Linux.

New in 0.94: a program that supports it can also set the radio's frequency over KISS.

## I need your reports

Most useful would be:

- a radio of the **NRF** kind,
- a **real BBS or node** through the terminal,
- an **APRS or packet program**, over Bluetooth or the cable.

Please open an [issue on GitHub](https://github.com/ok1cdj/UV-5R-Mini-TNC/issues) with the kind of radio, the firmware
version and what happened. The [repository](https://github.com/ok1cdj/UV-5R-Mini-TNC) has the source code, the full
manual and a description of [how it works inside](https://github.com/ok1cdj/UV-5R-Mini-TNC/blob/main/INSIDE.md).

SOFT TNC builds on other people's work: TNC BLE by KD8IAY, which showed how to transmit AFSK on this radio, Bandit by
cvhviz, which found how to read the audio without a wire, and the Open UV-5R Mini project itself. Thank you!

If you missed it, there is also an [SSTV receiver](/posts/uv5r-mini-sstv/) for the same radio.
