# SeedRing

**A concept project with a principal product designer**

**[Open the live site](https://seedring.design/)**. It's a demo, so the waitlist form doesn't save your email.

A principal product designer, who is also my sister, had an idea for a ring with flower seeds inside. You'd wear it, then bury it, and flowers would grow. She designed the ring and the website in Figma. I turned the designs into a working demo.

<picture>
  <source media="(max-width: 720px)" srcset="../assets/screenshots/seedring/01-site-phone.webp">
  <img src="../assets/screenshots/seedring/01-site.webp" alt="The SeedRing site on a laptop and a phone. A stone-like ring stands among flowers, bees and a butterfly, under the line Wear the future you want to grow.">
</picture>

The ring is a concept. The pictures are made with AI and aren't photos of a real product.

## Who did what

**The designer** had the idea, designed the rings and the first version of the site, and wrote most of its text.

**I** improved the design and directed the AI agents that wrote the code and made the new pictures. I decided how the site should work, sent work back when it didn't look right and approved what went online.

## From empty boxes to a working site

In the first design, the ring preview and the map were empty boxes. My first version made both work. Later I went through the whole site again, section by section.

<picture>
  <source media="(max-width: 720px)" srcset="../assets/screenshots/seedring/02-stages-phone.webp">
  <img src="../assets/screenshots/seedring/02-stages.webp" alt="The ring designer and the map in three stages. In the first design, the ring preview and the map are empty boxes. In my first version, both work. Now the designer fits on one screen and the map shows a green corridor with gaps.">
</picture>

The designer now fits on one laptop screen. You can also see the ring up close or on a hand.

## What I sent back

A lead agent split the work. Separate agents checked the design, the code and the speed. I reviewed the running site and sent back more than 50 screenshots of what to change. These are two examples.

<picture>
  <source media="(max-width: 720px)" srcset="../assets/screenshots/seedring/03-sent-back-phone.webp">
  <img src="../assets/screenshots/seedring/03-sent-back.webp" alt="Two before and after pairs. A ring that looked pasted on a finger is now a smaller ring that sits at the base of the finger. A still circle with a bracelet is now a circle with the ring, falling seeds, soil and a growing plant.">
</picture>

The top of the page was a still picture too. Now the flowers sway and bees fly between them. The first try bent the flowers like a magnifying glass, so I sent that back as well.

## Bury your ring on the map

The old map showed dots on a grey city. It didn't explain why a ring should go there. Now a green line joins two parks, with gaps along the way. You bury your ring in a gap, and a flower closes it.

<picture>
  <source media="(max-width: 720px)" srcset="../assets/screenshots/seedring/04-bury-phone.webp">
  <img src="../assets/screenshots/seedring/04-bury.webp" alt="The Berlin map twice. First, the ring waits at a gap in a green line between two parks. After it is buried, a flower stands there and the line is closed.">
</picture>

## What works and what's made up

<picture>
  <source media="(max-width: 720px)" srcset="../assets/screenshots/seedring/05-what-works-phone.webp">
  <img src="../assets/screenshots/seedring/05-what-works.webp" alt="What works: the ring designer and the map. Made up as examples: the planting data, the notes and the partners. Still missing: a waitlist that saves emails, and proof that the ring breaks down and its seeds grow.">
</picture>

## How it was checked

- **Tests.** 40 automatic tests run at laptop and phone size. In the release version, 70 of the 80 runs passed. The other 10 were skipped on purpose because they only apply to one of the two sizes.
- **Screen sizes.** A script checked the map at 19 window sizes, for every city and seed.
- **Speed.** On a simulated slow phone, the main picture appears after 2.0 seconds. Before, it took 5.4.
- **A second opinion.** A different AI model reviewed the code before release and raised 8 points. Seven were fixed. One was left as it is, because a test showed that part working.

I haven't tested it in Firefox or on a range of real phones yet.

## Where it stands

SeedRing may stay a concept. To become a real product, it would need a waitlist that saves signups, real planting data and a ring tested in soil. The source code is private.

<sub>Map: [OpenFreeMap](https://openfreemap.org), © [OpenMapTiles](https://openmaptiles.org), data from [OpenStreetMap](https://www.openstreetmap.org/copyright). Flower photos, cropped: see the [photo credits](https://seedring.design/photo-credits.html) for each photographer and licence.</sub>

[All six projects](../README.md) · [How I work](https://github.com/gokselkacar/how-i-work) · Next, [START Employability Score](start-employability-score-application.md)
