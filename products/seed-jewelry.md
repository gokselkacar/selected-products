# Seed Jewelry

**Personal project, shared with a co-owner · Concept**

What would a ring designer need to show someone who plans to plant the ring later? I designed SeedRing around a choice of city, seeds and ring design. I built the configurator, map and waitlist with AI coding agents.

![Reef Bloom ring beside the city, seed and design choices in the configurator](../assets/screenshots/seed-jewelry/02-configurator.webp)

## What changes with the selection?

The idea is a biodegradable ring that carries native plant seeds. The site describes three steps. Choose a design, wear it, then bury it.

The configurator explains the seed choice and updates the flower imagery and summary. The planting map uses the chosen seed to suggest gaps in local pollinator corridors. The visitor can filter by seed and coverage.

The screens show the concept. They do not establish that a ring biodegrades, seeds germinate or a planting site improves a corridor.

## Screens

<details>
<summary>Compare a second ring with the planting map</summary>

**Moss Wave**

![Moss Wave design and the corresponding selection summary](../assets/screenshots/seed-jewelry/05-configurator-moss-wave.webp)

**Planting suggestions**

![Map with seed and coverage filters and suggested sites](../assets/screenshots/seed-jewelry/03-map-recommendations.webp)

</details>

<details>
<summary>See how the site explains the concept</summary>

**The ring and the flowers**

![Seed Jewelry homepage hero](../assets/screenshots/seed-jewelry/00-home-hero.webp)

**How the idea works**

![Seed Jewelry process section](../assets/screenshots/seed-jewelry/01-process.webp)

**The proposed planting cycle**

![Concept page showing the ring and the proposed planting cycle](../assets/screenshots/seed-jewelry/04-science-section.webp)

</details>

## How it is built

Vite and React run the site. Leaflet displays the map. The waitlist form posts to a serverless endpoint, so the concept needs no always-on backend. Playwright tests cover the copy, the responsive layout, the map and the form.

```mermaid
flowchart TD
    V[Visitor] --> R[Vite and React site]
    R --> C[Configurator state]
    C --> S[Seed recommendations]
    C --> M[Leaflet planting map]
    R --> W[Waitlist form]
    W --> E[Serverless waitlist endpoint]
```

The original source is private.

[All six projects](../README.md) · [How I work](https://github.com/gokselkacar/how-i-work) · Next, [START Employability Score](start-employability-score-application.md)
