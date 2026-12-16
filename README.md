# El mapa de una Galicia fortificada

**English** · [Español](README.es.md)

**[Read the piece →](https://samuelcalseoane.github.io/castros_galicia/)**

An interactive data-journalism feature about the *castros* of Galicia: the fortified hilltop settlements of the Iron Age that shaped the landscape of north-west Iberia for almost a thousand years. It maps 50 sites and explains how they were defended, how people lived in them and how they changed through Romanisation.

The piece itself is in Spanish.

## Context

I made it during the official Master's Degree in Journalistic and Audiovisual Production at the Universidade da Coruña (MPXA, specialisation in Advanced Multiplatform Journalism, 2025–2026), for the data-journalism course. The brief was to produce a data-driven feature. I took on the whole piece: research, data collection and verification, writing, visual design and development.

My background is in computer engineering, so I built the piece from scratch in code instead of using a visualisation tool. Every element of the page is a design and editorial decision.

## What the piece contains

- **Interactive map** of 50 castros over Galicia's provincial boundaries. 30 sites have a full record (location, landscape type, chronology, description and source) that opens on click; 20 more are shown as context points.
- **Settlement patterns**: distribution by province and by landscape (coast, estuary, interior, mountain, urban, sanctuary, large *citania*).
- **Timeline** of the castro model from the Iron Age to the first centuries AD.
- **Anatomy of a settlement**: a diagram of walls, ditches, roundhouses and access routes.
- **Three case studies** at three different scales: Baroña (on the sea), Santa Trega (over the mouth of the Miño) and San Cibrao de Las (a large interior *citania*).
- **Sources and methodology** at the end of the page.

## Data and verification

- Each of the 50 sites carries its own source in the data file (`src/data/castros.ts`). The main ones are Turismo de Galicia's records (27 sites) and OpenStreetMap (19), with published archaeological literature and local tourism sources for the rest.
- Coordinates were checked one by one. Where a fact was not well established, the piece uses the most cautious version.
- Base map and provincial boundaries: Instituto Geográfico Nacional (IGN) and OpenStreetMap. Photographs of Baroña, Santa Trega and San Cibrao de Las: Wikimedia Commons, credited under each image.

## Editorial decisions

The first version read like a data dashboard: "this work analyses the distribution…", "case 01", tags without verbs, interface instructions such as "scroll". I rewrote the copy so it reads as a feature article:

- Section titles that tell the story instead of naming the format.
- Captions written as sentences.
- No interface jargon.
- The method explained inside the text instead of in a separate technical box.

The block "in collaboration with RUELA" is part of the exercise: it simulates editorial sponsorship using RUELA, a local-culture discovery app that is my own project. It is not a real commercial partnership.

## Technology

- React 19, TypeScript and Vite.
- D3 for the map and the charts, with the provincial boundaries as GeoJSON.
- CSS modules, one per component.
- Automatic deployment to GitHub Pages with GitHub Actions on every push to `main`.

```bash
npm ci
npm run dev      # local development
npm run build    # production build in dist/
```

## Structure

```text
src/
  data/castros.ts         the 50 sites: coordinates, type, chronology, description and source
  data/galicia.geojson    provincial boundaries
  components/             one component per section of the piece (map, timeline, diagram, case studies…)
public/assets/            photographs and logos
.github/workflows/        build and deployment to GitHub Pages
```
