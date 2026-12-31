# Shop Location Map

> Where to open a shop in Bahrain, by area, in English and Arabic.

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

## Overview

A web map that helps someone choose a location before opening a shop: where each type of business is crowded, where there is room, how two areas compare and what is around an exact spot.

## Features

- Counts and density by area for seven business types
- Ranks areas by what matters to you: little competition, activity, parking, schools, malls
- Shows how a spot compares with the rest of Bahrain and what is around it
- Parking, schools, malls and the nearest main road and how far a short walk gets within a chosen distance
- A printable report and CSV export
- A card for every place with its sources and their dates
- One request to add, remove or correct several shops at once, checked before the map changes
- English and Arabic, and a one-tap way to report a problem
- Search an area, use your location, share a view by link, add it to the home screen
- Find a shop or a chain by name, in either language
- What an area is short of, against the mix across Bahrain
- Save up to three spots and compare them side by side
- Opens without a connection after the first visit
- Data rebuilt and checked every day, with no manual step

## How it works

```mermaid
flowchart LR
    A[Government open data] --> C[Daily build and checks]
    B[OpenStreetMap via Overture] --> C
    C --> D[Website]
    D --> E[Map and reports in the browser]
```

## Screenshots

<table>
<tr>
<td width="50%" align="center"><img src="images/map1.jpg" alt="Explore"><br><sub>Explore</sub></td>
<td width="50%" align="center"><img src="images/map2.jpg" alt="Around a spot"><br><sub>Around a spot</sub></td>
</tr>
<tr>
<td width="50%" align="center"><img src="images/map3.jpg" alt="Compare two areas"><br><sub>Compare two areas</sub></td>
<td width="50%" align="center"><img src="images/map4.jpg" alt="Phone view" width="220"><br><sub>Phone view</sub></td>
</tr>
<tr>
<td width="50%" align="center"><img src="images/map5.jpg" alt="Fewer than usual in an area"><br><sub>Fewer than usual in an area</sub></td>
<td width="50%" align="center"><img src="images/map6.jpg" alt="Find by name"><br><sub>Find by name</sub></td>
</tr>
<tr>
<td width="50%" align="center"><img src="images/map7.jpg" alt="Saved spots"><br><sub>Saved spots compared</sub></td>
<td width="50%" align="center"><img src="images/map8.jpg" alt="Pick areas"><br><sub>Areas ranked by what matters to you</sub></td>
</tr>
</table>

## Tech stack

- TypeScript and Vite
- SVG map
- Python data build
- GitHub Actions

> [!NOTE]
> Business data: Bahrain Open Data Portal (data.gov.bh), dated 2026-04-28. Land and roads: OpenStreetMap contributors (ODbL) through Overture Maps Foundation. It is not a live feed, and area borders are approximate.
