---
title: "PathProfile: Terrain Profiles and Line of Sight for VHF and Microwave Links"
date: 2026-12-18T12:00:00+01:00
draft: false
tags: [VHF, Microwave, Propagation, Web app, Tools]
thumbnail: img/pathprofile/thumb.jpg
share_img: /img/pathprofile/wide.png
---

Before you carry a 10 GHz dish up a hill, you want to know one thing: can the two antennas actually see each other?
On VHF, UHF and especially microwaves the answer depends on the terrain between the stations, the curvature of the
Earth and the Fresnel zone. For years Czech hams used a website called vyskopis.cz for this. It is gone, so I wrote a
replacement: **[PathProfile](https://profile.ok1cdj.com)**. It is free, runs in the browser and speaks English and
Czech.

<!--more-->

![PathProfile: Sněžka to Milešovka, 129 km on 3 cm](/img/pathprofile/overview.jpg)

## Quick start

Open [profile.ok1cdj.com](https://profile.ok1cdj.com) and enter two points, A and B. Any of these works:

- a **locator**, 4 to 10 characters (`JO70FD`, or more precisely `JO70FD12AB`). The centre of the square is used, so a
  4-character locator can be tens of kilometres off;
- **coordinates** in degrees (`50.0833, 14.4167`);
- a **click in the map**: the first click sets A, the second sets B, and both markers can be dragged;
- the ⌖ button for **your current location**;
- a **place name** such as `Sněžka` or `Praděd`, searched in Mapy.com;
- the name of a **saved station**, e.g. a contest callsign you use often.

Pasting a pair like `JO70FD JN79IR` into field A fills both points at once. Then set the antenna heights above ground
and the frequency (all bands from 6 m to 12 mm are presets, any other frequency works too). The profile appears
immediately.

## Reading the chart

The chart shows a vertical cut through the landscape along the great-circle path:

- **terrain**, drawn on top of the **Earth's bulge** (the darker band at the bottom). The bulge depends on the
  k-factor: 4/3 is the standard atmosphere, 2/3 a pessimistic case, 1 no refraction and ∞ a flat Earth;
- the **straight line between the antennas** (red);
- the **first Fresnel zone** (light blue) and its **60 % boundary** (dashed);
- a label at the **worst point** with the clearance in metres and in % of the Fresnel zone.

The vertical scale is exaggerated (the ratio is shown at the bottom left), otherwise a 130 km path would be a flat line.
Hover over the chart and you get distance, terrain height, clearance and locator of that point, and the same spot is
marked on the map. It works the other way round too.

The result is one of three:

- **Clear path**: at least 60 % of the first Fresnel zone is free along the whole path.
- **Marginal path**: there is line of sight, but terrain enters the 60 % zone, so expect extra loss and fading.
- **Obstructed path**: terrain cuts the line between the antennas.

The example above, Sněžka (1603 m) to Milešovka (834 m) on 10 GHz with 10 m masts, is clear: the worst point is just
below Sněžka, where 37 m of clearance is 331 % of the Fresnel zone. Next to the status you get the distance (129.1 km),
both azimuths (261.7° and 80.3°), the antenna elevation angles for aiming dishes, the free-space loss (155.0 dB) and an
estimate of the diffraction loss.

## Trees, buildings and the clutter-free zone

The elevation data is **bare terrain**: no forests, no buildings. That is fine for a mountain top, but not for a
station in the woods. So you can add one clutter height (typically 20 to 30 m of forest) to every point of the path
except the end points.

This raises a new problem. With clutter switched on, the forest right next to your own antenna can "block" the path,
even though your mast is above the trees or you stand in a clearing. That is what the **no clutter near stations**
setting is for: within this distance of both antennas, no clutter is added.

Here is Sněžka to Praděd on 2 m with 20 m of forest. On 144 MHz the Fresnel zone is huge, and the trees just before
Praděd cut the path: **obstructed, −58 % F1**, with 12.8 dB of diffraction loss on top of the 117.8 dB free-space loss.

![Sněžka to Praděd on 2 m with 20 m of forest along the whole path: obstructed](/img/pathprofile/clutter-obstructed.jpg)

Tell the app that there are no trees within 300 m of the antennas and the same path is **clear, 117 % F1**,
with no diffraction loss:

![The same path with no clutter within 300 m of the stations: clear](/img/pathprofile/clutter-free-zone.jpg)

Changing the antennas, frequency, k-factor or clutter doesn't download anything new, so the result updates while you
type. You can play with the numbers as much as you like.

## Link budget

A clear path is only half of the answer. The other half is whether the signal is strong enough. The **Link budget…**
button below the result opens a dialog for each station's power, antenna gain, feeder loss and receiver noise
figure. The direction switch picks who transmits. You get:

- EIRP and the **received power** in dBm, µV across 50 Ω and S-units (VHF scale, S9 = −93 dBm);
- the **receiver noise** in the bandwidth of the mode;
- the **SNR** and the **margin** above what the mode needs.

| Mode | Bandwidth | Required SNR |
|------|-----------|--------------|
| CW   | 500 Hz    | 3 dB         |
| SSB  | 2.7 kHz   | 10 dB        |
| FM   | 12 kHz    | 12 dB        |

Bandwidth and required SNR can be changed, and the mode then becomes *Custom*.

![Link budget for the Sněžka to Milešovka path: 1 W into 30 dBi dishes on 10 GHz](/img/pathprofile/link-budget.jpg)

With 1 W into 30 dBi dishes on both ends, the 129 km path on 3 cm gives −67 dBm at the receiver: S9+26 and a margin of
76 dB for CW. Line of sight on microwaves is a lot of signal.

{{< callout warning "Thermal noise only" >}}
The noise is thermal noise plus the receiver noise figure. On 50 and 144 MHz the external noise (interference, cosmic
noise) is often much higher, and fading and polarisation losses are not included. Take the margin as an upper bound.
{{< /callout >}}

## Sharing and saving

- **Copy link**: the URL holds all the settings, so anyone who opens it gets the same result. This is handy for
  contest planning or for a "can we work each other from here?" e-mail.
- **Saved stations** and **saved paths** stay in your browser only. Only the settings are stored, not the elevation data.
- **PNG** export of the chart with the results, **JSON** export of inputs and results for further processing.
- Light and dark mode, Czech and English, a locator grid on the map, and three map styles: outdoor, basic and aerial.

## Under the hood

The map tiles and the elevation data come from [Mapy.com](https://mapy.com), the Czech map service. Their elevation
model has a resolution of about 30 m. A path is sampled at that resolution,
up to 2048 points, so long paths use a coarser step (63 m for the 129 km example).

The frontend is plain JavaScript with Leaflet, without a build step or framework. A small Node.js (Fastify) server
in Docker sits in between. It keeps the Mapy.com API key on the server, proxies the map tiles and asks for the
elevation profile. Following the Mapy.com terms, nothing is cached or stored on the server.

All the radio math lives in one module, shared by the browser and the server: locators, great-circle geodesy, Earth
curvature with the k-factor, the Fresnel zone, and diffraction over a single knife edge per
[ITU-R P.526](https://www.itu.int/rec/R-REC-P.526). To make sure the numbers are right, I wrote a second, independent
implementation in Python. It generates test vectors, and the JavaScript code must match them in the tests.

## Limitations

PathProfile is a planning aid, not a guarantee of a contact:

- the elevation data is bare terrain with about 30 m resolution, so real forests, buildings and masts are only
  approximated by one clutter height;
- the obstacle loss is a single knife-edge estimate; several obstacles in a row and reflections are not modelled;
- tropospheric conditions (inversions, ducting) are not modelled, so real paths can be better or worse.

## Try it

**[profile.ok1cdj.com](https://profile.ok1cdj.com)**: a help page is built into the app. More of my tools are at
[apps.ok1cdj.com](https://apps.ok1cdj.com). If you find a bug or a path where the result looks wrong, let me know.
