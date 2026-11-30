---
title: "ESP32-ATV on 13 cm: Beacon, Receiver and Live TX from a Phone"
date: 2026-12-08T06:00:00+01:00
draft: false
tags: [ESP32-ATV, DATV, ESP32, 13cm, Android]
series: [ESP32-ATV]
thumbnail: img/esp32-atv/thumb-13cm.png
share_img: /img/esp32-atv/atvrx-rx-tx.png
---

In the [first part](/posts/esp32-atv-overview/) I introduced the idea. Now it's time for the hands-on part: the 13 cm
setup with two XIAO boards and a phone. The XIAO ESP32-C3 transmits and the XIAO ESP32-S3 receives. The phone can drive
either of them.

<!--more-->

{{< callout warning "Licence needed for transmitting" >}}
13 cm (2.3–2.45 GHz) is shared with Wi-Fi. **Transmitting requires an amateur radio licence**. Use your own callsign,
and stay within your national band plan. The receiver alone needs no licence.
{{< /callout >}}

## What you need

| Part | Note |
|---|---|
| Seeed **XIAO ESP32-S3** (or S3 Plus) | the receiver; an antenna on U.FL (the Wi-Fi kit antenna is fine on a desk) |
| Seeed **XIAO ESP32-C3** | the transmitter; an antenna on U.FL |
| a **USB-C OTG** cable or adapter | the phone powers the board |
| an **Android 9+** phone, ARM | tested on a OnePlus 10 Pro |

That's it: two small boards and a phone you already have.

## Frequency: 2345.000 MHz

All defaults use **2345.000 MHz**, in the 2322–2355 MHz ATV segment of the IARU Region 1 band plan. One lesson learned the
hard way: **avoid multiples of 20 MHz** (2320, 2340, 2360 …). The S3's PLL has a spur of its own exactly there, 12–28 dB
above the noise, right inside the signal. I used 2340 MHz for the first weeks, and I wondered why things behaved strangely.

## Step 1: firmware

From the app: connect the board through OTG, then use menu ⋮ → **Firmware** → *Write firmware into the connected board*.
The app recognises the chip by itself (S3 → receiver, C3 → transmitter), downloads the current firmware, writes it,
checks it and restarts the board. As an alternative, the [web flasher](https://ok1cdj.github.io/ESP32-ATV/flasher/) does
the same from Chrome or Edge on a computer.

## Step 2: the beacon (ESP32-C3)

The firmware from the web **transmits nothing** until you store a beacon with *your* callsign in it:

1. Connect the C3, switch the app to **TX**, and set the frequency, symbol rate, callsign and picture (test card, camera,
   or your own picture / video). Set the sound too: the callsign in Morse is a nice touch.
2. Tap **Save as beacon**. The phone records the loop, encodes it as DVB-S2 and stores it in the C3's flash. This takes
   about half a minute.
3. Unplug the C3 and power it from a power bank or a charger. It now transmits the loop by itself after every power-up.

**Tip:** for low symbol rates (40–66 kS/s), use **short frames**. The first picture then comes after 5–8 s instead of
30–60 s. Part 4 explains why.

![The beacon at 40 kS/s received on the PC](/img/esp32-atv/2026-10-13_rx_40k.png)

## Step 3: receiving (ESP32-S3)

Connect the S3 to the phone, switch to **RX**, pick a preset (e.g. *2345.000 Beacon 50k QPSK 3/4 short*) and press
**Start**. The app looks for the signal with an FFT, tunes to it and starts the demodulator. Some practical notes:

- **Gain:** use 10 dB on a desk, and 30 dB or more over a distance. Too much gain with a strong signal overloads the
  receiver, and the MER drops.
- **Symbol rates** go from 40 to 400 kS/s. OK1PHU received 400 kS/s from a PlutoSDR.
- **MER** is the main quality figure. QPSK 3/4 needs about 5 dB.
- The **drift** line shows how fast the app follows the transmitter's crystal. A cold C3 moves by kilohertz, up to about
  260 Hz/s, while it warms up.
- **● REC** records the stream exactly as received, with a `.srt` file of MER / CNR every second. Play it back in VLC.

![Reception at 333 kS/s](/img/esp32-atv/2026-10-13_rx_333k.png)

## Step 4: live TX from the phone

Plug the C3 into the phone instead of the S3, switch to **TX** and press **Start TX**. The phone does all the heavy
lifting: camera or file → H.264, microphone / CW ID → AAC, transport stream, DVB-S2 encoding. The C3 only modulates.

![TX screen: test card from the phone](/img/esp32-atv/atvrx-tx.png)

- **AMP** is the digital drive level (300 = 0 dB, a few mW, not measured). On a desk with the antennas close, use 30–95,
  or the receiver overloads.
- **Keep the C3 and its antenna away from the phone.** Lying next to it, the signal came 20 dB weaker and did not decode.
- QPSK and 8PSK are both supported. On the bench, QPSK 3/4 at 333 kS/s gave a MER of 15 dB, and 8PSK 2/3 gave 16 dB.

## Step 5: calibrate the carrier leakage

The C3 leaks its carrier: a tone in the middle of the signal at about −34 dBc. It limits reception at low levels. The app
can null it: connect **both boards through a USB hub** and use menu ⋮ → *Transmitter calibration (S3 + C3)*. The S3
measures the tone while the C3 searches for the right DC correction. After a 60 s warm-up, the search takes about
20 seconds and typically takes **20 dB** off.

The catch: the leakage moves a little every time the C3 starts, so a stored value only gives about 9 dB. For the best
result, calibrate just before transmitting. Part 4 has more about this.

## More power?

The C3 has a **PA enable output on GPIO3**: high while transmitting (when armed), with 5 ms of lead before the RF starts.
It is off by default. That's the way to key an external amplifier for real paths.

## Links

- Full guide: <https://ok1cdj.github.io/ESP32-ATV/>
- APK: [Releases](https://github.com/ok1cdj/ESP32-ATV/releases) · [web flasher](https://ok1cdj.github.io/ESP32-ATV/flasher/)
- PC tools (Linux): see the [README](https://github.com/ok1cdj/ESP32-ATV#readme)

Next week: **the ESP32-C5**, one board that both transmits and receives, on 13 cm as well as 6 cm.

{{< series >}}
