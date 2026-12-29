---
title: "Baofeng UV-5R Mini: Which Alternative Firmware?"
date: 2026-12-29T19:30:00+01:00
draft: false
tags: [Baofeng, UV-5R Mini, Firmware, Handheld, Open Source]
thumbnail: img/uv5r-mini-firmware/thumb.jpg
share_img: /img/uv5r-mini-firmware/wide.jpg
---

The Baofeng UV-5R Mini is a cheap little handheld with a colour display and Bluetooth. In the last few weeks it has
also become something more interesting: a radio you can reprogram. There is now a whole family of alternative firmwares,
from a lightly improved factory one to a complete open-source rewrite with its own app catalogue. Here is what exists at
the end of 2026, and which one I would pick.

<!--more-->

![My two UV-5R Minis, on the left with SQ3A Edition, on the right with Open UV-5R Mini, both running my SOFT TNC app](/img/uv5r-mini-firmware/two-radios.jpg)

{{< callout info "At your own risk" >}}
None of these firmwares comes from Baofeng, and none of the authors promises that flashing is safe. A wrong file or a
failed update can leave you with a dead radio. Things also change almost daily: this overview is from
**29 December 2026**, so check the project pages before you flash.
{{< /callout >}}

## First, find out which radio you have

This is the most important step. Radios that look the same from the outside need **different files**:

1. **MENU → Radio Info** shows the firmware and hardware version.
2. Switch the radio off, then hold **8** while you switch it on. For about a second the display shows the suffix,
   `NRF` or `NRFB`.

| Suffix | Factory firmware | Hardware |
|---|---|---|
| NRF | V0.27 | V1.7 |
| NRFB | V0.04 | V1.7 |
| NRFB | V0.05 | V1.7 |
| NRF | V0.26 | V1.0 (older, needs its own build) |

Write all three values down **before** the first flash, because the new firmware may show something else. Never put a file
for one kind on another. For example, a V0.05 radio that is sent the V0.04 file erases its firmware and doesn't start.

## The options

### Open UV-5R Mini

[Open UV-5R Mini](https://github.com/MegaTheLEGEND/Open-UV5R-Mini) by MegaTheLEGEND and contributors is the project most
of the others build on. It is a new firmware written in C, not a patched factory one. Version 1.0.28 came out yesterday.

What makes it special is **apps**. You add and remove them from a web page, over the cable or Bluetooth, without
flashing the whole radio again. The catalogue has a spectrum display and waterfall, APRS, SSTV, a satellite app,
receive-only digital voice modes, and a few games. You can also write your own.

The authors are honest about its state: it is "not a finished radio", and parts of it are tested only on a PC. Some
apps, such as the digital voice ones, need a wire soldered inside the radio.

### SQ3A Edition

[SQ3A Edition](https://uv5r.sq3a.pl/) is a Polish fork of Open UV-5R Mini that concentrates on everyday use. It has a
reworked menu with search, Multiwatch, configurable keys, several S-meter styles, a web programmer and an Android app.
It runs apps too. The current stable version I know of is 2.3.8, from 28 December.

### MM9PDY

[MM9PDY's firmware](https://github.com/pskillen/mm9pdy-firmware) takes the opposite approach: it is **Baofeng's own
firmware with a few features added**. You get up to 24 named zones, a programmable centre button, a quick menu, colour
themes and a signal graph, and everything else behaves as it did. You install it from the browser with
[Codeplug Studio](https://codeplug.mm9pdy.net), which checks that your stock file matches your radio. There are no
apps.

### Others

- [SV1TSD SuperMini](https://github.com/nikantgr/Baofeng-UV-5R-Mini-SV1TSD-firmware-mod) keeps the familiar Baofeng
  interface and adds seven built-in apps, including a wide-band signal search, a spectrum and a waterfall. It has files
  for all four kinds of radio; the author calls the ones for NRF V0.26 and NRFB V0.04 experimental.
- [UV-5R MINI RADIO MOD](https://github.com/jakegarrett13-afk/UV-5R_MINI_RADIO_MOD) is a separate open-source firmware
  with text messages between radios, a frequency and tone search and a fox-hunting meter. It is made for NRFB V0.05 only,
  doesn't support Bluetooth and no longer works with CHIRP.
- [MiniOS](https://github.com/alyannaholdings/MiniOS-UV5R-Mini) is based on Open UV-5R Mini and adds, among other
  things, a link to an external Meshtastic node. It is a test release for NRFB V0.05.

## Side by side

| Firmware | Based on | Radios (hardware V1.7) | Installable apps |
|---|---|---|---|
| Open UV-5R Mini | new code | NRF V0.27, NRFB V0.04 and V0.05 (also V1.0) | **yes** |
| SQ3A Edition | Open UV-5R Mini | NRF V0.27, NRFB V0.04 and V0.05 | **yes** |
| MM9PDY | factory firmware | NRF V0.27, NRFB V0.04 and V0.05 | no |
| SV1TSD SuperMini | factory interface | NRF V0.27, NRFB V0.04 and V0.05 (also V1.0) | no, 7 built in |
| RADIO MOD | separate project | NRFB V0.05 | no, built in |
| MiniOS | Open UV-5R Mini | NRFB V0.05 | see the project page |

## Which one would I pick?

- **You want a better Baofeng and no surprises:** MM9PDY.
- **You want to experiment and try apps:** Open UV-5R Mini.
- **You want apps and a more polished radio for daily use:** SQ3A Edition.

I have two radios, both NRFB with factory V0.05. One runs SQ3A Edition 2.2.9b, the other Open UV-5R Mini 1.0.28. I have
used only these two firmwares myself; the rest of this overview comes from the projects' own documentation.

## Before you flash

- **Get the right cable.** The first installation goes over the programming cable (K1 type), not over Bluetooth.
- **Push the plug all the way in.** My first two attempts on the second radio failed because the plug wasn't fully
  seated. Nothing was written, and the third attempt worked.
- **Back up your channels** and charge the battery.
- **Have the stock file for your exact radio ready** before you start. Baofeng doesn't publish it; the projects link to
  unofficial copies.
- **Use Chrome or Edge on a computer.** The web flashers need a browser that can talk to a serial port.
- **Don't interrupt the update.**

And the usual reminder: open firmware may let you transmit where the factory one doesn't. Your licence still decides
where you may.

## What next

The apps are the reason I got interested. I have written two of them: an SSTV receiver and a software TNC for APRS and
packet radio. Neither needs any modification of the radio. **Tomorrow I'll show the SSTV one**, just in time: according to
ARISS, the ISS should start sending pictures on 437.550 MHz on 31 December.
