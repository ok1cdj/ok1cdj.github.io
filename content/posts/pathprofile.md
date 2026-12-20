---
title: "PathProfile: Terrain Profiles and Line of Sight for VHF and Microwave Links"
date: 2026-12-18T12:00:00+01:00
lastmod: 2026-12-20T20:00:00+01:00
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

{{< callout info "Updated 20 December 2026" >}}
New since the first version: the [highest point of a locator square](#highest-point-of-a-square), a more realistic
[diffraction model with gas and rain losses](#diffraction-gases-and-rain), and an [MCP server](#ask-your-ai-assistant-mcp)
so that AI assistants can compute paths for you. The numbers in this post are updated to match.
{{< /callout >}}

## Quick start

Open [profile.ok1cdj.com](https://profile.ok1cdj.com) and enter two points, A and B. Any of these works:

- a **locator**, 4 to 10 characters (`JO70FD`, or more precisely `JO70FD12AB`). The centre of the square is used, so a
  4-character locator can be tens of kilometres off. For a 6- or 8-character locator, one click moves the point to the
  [highest spot of the square](#highest-point-of-a-square);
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
both azimuths (261.7° and 80.3°), the antenna elevation angles for aiming dishes, the free-space loss (155.0 dB), the
diffraction loss (none here) and, on 3 cm, 2.0 dB of absorption in oxygen and water vapour: 156.9 dB in total.

## Trees, buildings and the clutter-free zone

The elevation data is **bare terrain**: no forests, no buildings. That is fine for a mountain top, but not for a
station in the woods. So you can add one clutter height (typically 20 to 30 m of forest) to every point of the path
except the end points.

This raises a new problem. With clutter switched on, the forest right next to your own antenna can "block" the path,
even though your mast is above the trees or you stand in a clearing. That is what the **no clutter near stations**
setting is for: within this distance of both antennas, no clutter is added.

Here is Sněžka to Praděd on 2 m with 20 m of forest. On 144 MHz the Fresnel zone is huge, and the trees just before
Praděd cut the path: **obstructed, −58 % F1**. Both 10 m masts stand inside the 20 m forest, and the app says so: the
diffraction loss, 7.1 dB on top of the 117.8 dB free-space loss, is computed as if the antennas were at the treetops,
and the loss in the trees themselves is not included.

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

With 1 W into 30 dBi dishes on both ends, the 129 km path on 3 cm gives −68.9 dBm at the receiver: S9+24 and a margin
of 74 dB for CW. Line of sight on microwaves is a lot of signal.

{{< callout warning "Thermal noise only" >}}
The noise is thermal noise plus the receiver noise figure. On 50 and 144 MHz the external noise (interference, cosmic
noise) is often much higher, and fading and polarisation losses are not included. Take the margin as an upper bound.
{{< /callout >}}

## Highest point of a square

Contest and portable operators rarely care about the centre of a locator square. They want the highest spot in it.
For a 6- or 8-character locator, a **▲ Highest point of the square** button appears under the point. One click and the
point moves to the highest terrain inside the square, found on the 30 m elevation grid.

Here is JO70UR to JN79IR on 23 cm. From the centres of the two squares, the path is obstructed right next to A
(−250 % F1):

![JO70UR to JN79IR from the centres of the squares: obstructed](/img/pathprofile/highest-point-before.jpg)

Move both points to their highest spots, Sněžka (1603 m) and a 584 m hill in JN79IR, and the 136 km path is clear,
with 167 % of the Fresnel zone free:

![The same squares from their highest points: clear](/img/pathprofile/highest-point.jpg)

A 6-character square (about 6 × 4.6 km) is searched on a 90 m grid first and then refined to 30 m around the best
candidates, so the answer takes well under a second. 4-character squares are too large for this.

## Diffraction, gases and rain

The first version estimated the obstacle loss as a single knife edge: the worst point of the path, treated as a sharp
ridge. That is fine for one hill, but it ignores a second hill behind the first one, and it is far too optimistic for a
smooth path that just grazes the curvature of the Earth.

PathProfile now uses the method that [ITU-R P.526](https://www.itu.int/rec/R-REC-P.526) recommends for a general
terrestrial path: the Bullington construction over the real profile, combined with diffraction over a smooth spherical
Earth fitted to it. It covers line-of-sight and over-the-horizon paths, several obstacles and smooth terrain. The
single knife-edge figure is still shown next to it for comparison.

The numbers can be noticeably higher than before. A perfectly flat 20 km path with 10 m masts on 23 cm grazes the
Earth's bulge with 12 % of the Fresnel zone free: a single knife edge says 4.6 dB, the smooth Earth really costs about
17 dB. Paths with good clearance don't change at all.

On the GHz bands, the absorption in oxygen and water vapour ([ITU-R P.676](https://www.itu.int/rec/R-REC-P.676), sea
level, 7.5 g/m³) is now part of the total loss: about 0.015 dB/km on 3 cm and 0.18 dB/km on 12 mm, which is close to the
water vapour line at 22 GHz. Rain is shown separately, as a margin to keep rather than a loss you always have: for
heavy rain of 25 mm/h, [ITU-R P.838](https://www.itu.int/rec/R-REC-P.838) adds another 15.5 dB to the 129 km
Sněžka–Milešovka path on 3 cm.

![Sněžka to Milešovka on 3 cm: 2.0 dB in gases, 156.9 dB in total, 15.5 dB more in heavy rain](/img/pathprofile/losses.jpg)

One more change concerns the forest example above. When an antenna is lower than the clutter around it, the
general-path method would see the trees next to the antenna as a steep horizon and exaggerate the loss. As the ITU
Recommendation suggests, such an antenna is raised to the treetops for the diffraction calculation, and a note says
that the loss in the trees themselves is not included.

## Sharing and saving

- **Copy link**: the URL holds all the settings, so anyone who opens it gets the same result. This is handy for
  contest planning or for a "can we work each other from here?" e-mail.
- **Saved stations** and **saved paths** stay in your browser only. Only the settings are stored, not the elevation data.
- **PNG** export of the chart with the results, **JSON** export of inputs and results for further processing.
- Light and dark mode, Czech and English, a locator grid on the map, and three map styles: outdoor, basic and aerial.

## Ask your AI assistant (MCP)

PathProfile also speaks MCP, the Model Context Protocol, so AI assistants such as Claude can use it as a tool. Add the
server and ask in plain language, for example *"Is there line of sight from JO70UR to JN79IR on 23 cm, and what margin
do I get with 10 W CW?"*

- **Claude Code:** `claude mcp add --transport http pathprofile https://profile.ok1cdj.com/mcp`
- **Claude.ai / Claude Desktop:** Settings → Connectors → Add custom connector, with the address
  `https://profile.ok1cdj.com/mcp`

The assistant gets three tools: locator conversion, the path profile with an optional link budget (one or both
directions, CW, SSB, FM or your own bandwidth and SNR), and the highest point of a square. For a 6-character locator,
the path profile starts from the highest point of the square by default, which is what you usually want for portable
operation: for JO70UR to JN79IR it answers *clear* instead of *obstructed*. Every answer includes a link that opens the
same path in the web app.

No sign-up and no key are needed. The map data cost credits, so there are limits: 20 calculations an hour and 60 a day
per address.

## Under the hood

The map tiles and the elevation data come from [Mapy.com](https://mapy.com), the Czech map service. Their elevation
model has a resolution of about 30 m. A path is sampled at that resolution,
up to 2048 points, so long paths use a coarser step (63 m for the 129 km example).

The frontend is plain JavaScript with Leaflet, without a build step or framework. A small Node.js (Fastify) server
in Docker sits in between. It keeps the Mapy.com API key on the server, proxies the map tiles, asks for the
elevation profile and answers the MCP requests. Following the Mapy.com terms, no elevation data or tiles are cached or
stored on the server. The only thing it remembers is where the highest point of a square is, so a second search of the
same square needs a single elevation lookup.

All the radio math lives in one module, shared by the browser and the server: locators, great-circle geodesy, Earth
curvature with the k-factor, the Fresnel zone, diffraction per ITU-R P.526 and the gas and rain models. To make sure
the numbers are right, I wrote a second, independent implementation of the geometry in Python. It generates test
vectors, and the JavaScript code must match them in the tests. The ITU models are checked against hand calculations
and the tables published in the Recommendations.

## Limitations

PathProfile is a planning aid, not a guarantee of a contact:

- the elevation data is bare terrain with about 30 m resolution, so real forests, buildings and masts are only
  approximated by one clutter height;
- diffraction follows ITU-R P.526 over bare terrain plus one clutter height; reflections and the loss inside a forest
  around an antenna are not modelled;
- gas absorption assumes sea level and a standard atmosphere, and it is not estimated above 54 GHz;
- tropospheric conditions (inversions, ducting) are not modelled, so real paths can be better or worse.

## Try it

**[profile.ok1cdj.com](https://profile.ok1cdj.com)**: a help page is built into the app. More of my tools are at
[apps.ok1cdj.com](https://apps.ok1cdj.com). If you find a bug or a path where the result looks wrong, let me know.
