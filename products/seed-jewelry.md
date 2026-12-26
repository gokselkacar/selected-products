# Seed Jewelry

**Personal project with my sister · Concept**

**My sister brought the idea and the design. I turned them into a working website.**

**[Open the live site](https://seedring.design/)**. It's a demo, so the waitlist form doesn't save your email.

My sister imagined a ring with flower seeds inside. You'd wear it, then bury it so the ring could break down in the soil. She designed the rings, chose the colors and designed the site in Figma, a design tool. I built the site with AI tools that write code and kept improving it.

<picture>
  <source media="(max-width: 720px)" srcset="../assets/screenshots/seed-jewelry/01-designer-phone.webp">
  <img src="../assets/screenshots/seed-jewelry/01-designer.webp" alt="The ring designer on a laptop and a phone. Berlin, yarrow and the Reef Bloom ring are selected on both.">
</picture>

The ring is a concept. These images aren't photos of a real product. The site doesn't show whether the ring breaks down or the seeds grow.

## From her design to a working site

In my sister's first design, the ring preview and the map were empty boxes. I made both work. She then reviewed the site. Following her notes, I added a flower photo beside the chosen seed, removed the choice of material and made the wording clearer.

<picture>
  <source media="(max-width: 720px)" srcset="../assets/screenshots/seed-jewelry/02-from-mockup-phone.webp">
  <img src="../assets/screenshots/seed-jewelry/02-from-mockup.webp" alt="Three steps. My sister&#x27;s first design has an empty box for the ring preview. My first version from May 4 has a working city menu, seeds, rings and materials. The version from May 13 adds a flower photo and removes the materials. Below, her empty map box is next to the working map of Berlin.">
</picture>

I reviewed each section and redesigned the area around the map. Buttons now react when you point at them. The city menu matches the rest of the site. I also gave the chosen ring a lighter highlight.

## What changes when I choose a seed?

In Berlin, I switched from brown knapweed to yarrow. "Weberwiese courtyards" replaced "Gleisdreieck south edge" as the first of 3 suggested spots. The flower photo and map highlight changed too.

<picture>
  <source media="(max-width: 720px)" srcset="../assets/screenshots/seed-jewelry/03-one-choice-phone.webp">
  <img src="../assets/screenshots/seed-jewelry/03-one-choice.webp" alt="With brown knapweed, the first suggested spot is Gleisdreieck south edge. With yarrow, it is Weberwiese courtyards. The flower photo, the summary and the map highlight also change.">
</picture>

## What works and what's fictional

<picture>
  <source media="(max-width: 720px)" srcset="../assets/screenshots/seed-jewelry/04-what-works-phone.webp">
  <img src="../assets/screenshots/seed-jewelry/04-what-works.webp" alt="What works. Ring designer: Pick Berlin, Istanbul or New York. Choose from 3 seeds for that city and 4 ring designs. Map: Explore a real city map. Zoom in, or highlight planting spots by seed. Fictional data. Planting spots: I added fictional planting spots, coverage circles and planting counts to the code. Visitor notes: The notes from visitors who planted a ring are fictional. What&#x27;s still missing. Waitlist: The form checks the email format and shows a success message. It sends and saves nothing. The ring: The site offers no proof that the ring breaks down in soil or that its seeds grow.">
</picture>

## How it is built

The site runs in your browser without a server or database. I used AI to build the site, but no AI runs in it. The source code is private.

| Tool | Job |
|---|---|
| React | Displays the page and keeps track of your choices. |
| Vite | Builds the files the website needs. |
| Leaflet and OpenStreetMap | OpenStreetMap provides the city map. Leaflet makes it interactive. |
| Playwright | Runs my tests automatically in a browser. |

## How I tested it

I set up 9 browser tests for both laptop and phone sizes. Of 18 runs, 16 passed. I skipped 2 on purpose at phone size because they check laptop layouts. I tested the ring designer, map filters and zoom, and the waitlist form. I also checked the page at widths from 320 to 1,440 pixels.

## Where it stands

Seed Jewelry may stay a concept. I wanted to show how I work with a designer: I build something people can try, get notes and improve it. To become a real product, it would need real planting data, a waitlist that saves signups and tests of the ring in soil.

<sub>Map data © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright). Flower photos, cropped: [brown knapweed](https://commons.wikimedia.org/wiki/File:Centaurea_jacea_2025-07-23-8.jpg) by ReneeWrites, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), and [yarrow](https://commons.wikimedia.org/wiki/File:Yarrow_(Achillea_millefolium).jpg) by Petar Milošević, [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).</sub>

[All six projects](../README.md) · [How I work](https://github.com/gokselkacar/how-i-work) · Next, [START Employability Score](start-employability-score-application.md)
