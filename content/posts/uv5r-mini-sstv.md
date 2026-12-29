---
title: "SSTV from the ISS on a Baofeng UV-5R Mini, No Soldering"
date: 2026-12-30T06:00:00+01:00
draft: false
tags: [Baofeng, UV-5R Mini, SSTV, ISS, Satellite, Open Source]
thumbnail: img/uv5r-mini-sstv/thumb.jpg
share_img: /img/uv5r-mini-sstv/wide.jpg
---

The ISS is about to send pictures again. According to [ARISS](https://www.ariss.org/upcoming-sstv-events.html), the
"Holidays 2026" SSTV event starts on **31 December** and ends on **7 January**, on **437.550 MHz**. Usually you need a
receiver plus a phone or a PC to decode the pictures. I wrote an app that does it inside a Baofeng UV-5R Mini: the
picture appears line by line on the radio's own display.

<!--more-->

![Left: the test card as the radio received it. Right: the same picture on the radio's display](/img/uv5r-mini-sstv/received-and-radio.jpg)

The test card as the radio received it, and the same picture on its display. These two are from version 1.0, which still
used a soldered wire.

{{< callout info "This is a beta" >}}
I have tested the app on two radios with a signal from an IC-705, but **not yet on a real ISS pass**. This event will be
its first real test. If the pictures matter to you, record the audio with a second receiver as well.
{{< /callout >}}

## What it does

- Receives **Robot 36**, which the ISS will use this time, and **PD120**.
- Shows the picture on the display while it is coming in.
- Sends it over Bluetooth to a [web app](https://uv5r-sstv.ok1cdj.com/), which saves it.
- Lets you correct for the **Doppler shift** in the middle of a picture.

It only receives, and the radio **needs no modification**. The first versions needed a wire soldered inside. Since
version 1.4 the app reads the received audio inside the processor, purely in software. That trick was found by cvhviz in
the [Bandit](https://github.com/cvhviz/Open-UV5R-Mini) firmware. Thank you!

## What you need

- A Baofeng UV-5R Mini with the **Open UV-5R Mini** firmware or its **SQ3A Edition**. The factory firmware can't run
  apps. My [previous post](/posts/uv5r-mini-firmware/) explains the options, how to tell which radio you have, and the
  risks of flashing.
- For saving the pictures: **Chrome** on Android or on a computer. iPhones and Firefox don't support Web Bluetooth.
  Without the web app you still see the pictures on the radio.

## Installing the app

**Open UV-5R Mini:** open the [Apps page](https://megathelegend.github.io/Open-UV5R-Mini/remote.html#apps), connect the
radio, search for `SSTV` and press Install.

**SQ3A Edition:** use [this link](https://uv5r.sq3a.pl/remote.html?add=ok1cdj/UV-5R-Mini-SSTV#apps), press Add, connect
the radio and install SSTV under *Apps from other people*. On 29 December this worked for version 2.2.9b, but the page
stopped with a `404` error for versions 2.3.4 to 2.3.8, because files were missing on the server. The radio isn't changed
when that happens.

Then open SSTV on the radio, open [uv5r-sstv.ok1cdj.com](https://uv5r-sstv.ok1cdj.com/) in Chrome and connect.

## Try it before the pass

Don't wait for the ISS to find out whether it works. There is a test card for
[Robot 36](https://github.com/ok1cdj/UV-5R-Mini-SSTV/blob/main/testcard/robot36.wav) (38 seconds) and
[PD120](https://github.com/ok1cdj/UV-5R-Mini-SSTV/blob/main/testcard/pd120.wav) (2 minutes) as WAV files. Play one
through an FM transmitter you are licensed to use, at low power into a dummy load.

The radio should show the test card with OK1CDJ, as in the picture above. A few coloured specks are normal: they are the
price of Bluetooth, which takes 1 to 2 % of the audio samples.

If nothing arrives, press **A/B** twice on an empty frequency. `REST` should be around 400, `L` above 0 and `H` below
1023. The [README](https://github.com/ok1cdj/UV-5R-Mini-SSTV#if-nothing-is-received) says what to change if they aren't.

## During a pass

ARISS plans **Robot 36**: 36 seconds of picture, then 2 minutes of silence. The exact start and end times weren't
announced when I wrote this, so check the [ARISS page](https://www.ariss.org/upcoming-sstv-events.html). Any satellite
tracking app will tell you when the ISS flies over you.

1. Select **ISS 437.550** with **V/M**.
2. Tune with **UP** and **DOWN**, in 2.5 kHz steps. On 70 cm the signal is up to 10 kHz off, and three settings are
   enough for a whole pass:

| Part of the pass | Offset |
|---|---|
| ISS coming closer | **+7.5 kHz** (UP three times) |
| around the highest point | **0** |
| ISS moving away | **−7.5 kHz** |

3. If the picture is noisy, try one step either way. A picture in progress continues while you tune.
4. **Keep the web app connected.** The radio holds a picture only until the next one begins.

A Robot 36 picture survives a dropout of up to 12 seconds. A small directional antenna for 70 cm will help much more than
anything in the software.

You can upload what you receive to the ARISS SSTV gallery and get a certificate.

## I need your reports

What I would most like to hear about:

- a **real ISS pass**,
- radios of the **NRF** kind; both of mine are NRFB,
- radios that have **never been opened**. Mine both have the old wire inside, although the app didn't use it.

Please open an [issue on GitHub](https://github.com/ok1cdj/UV-5R-Mini-SSTV/issues) with the kind of radio, the firmware
version and the picture, even if it's a bad one. The source code is in the
[same repository](https://github.com/ok1cdj/UV-5R-Mini-SSTV), with a description of
[how it works inside](https://github.com/ok1cdj/UV-5R-Mini-SSTV/blob/main/INSIDE.md).

I'll add the first pictures from space here as soon as I have some. Good luck, and a happy new year!
