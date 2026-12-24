# Melanie van Enter — Geospatial Portfolio

A static, responsive personal GIS portfolio for GitHub Pages. The site has no build step, framework, paid hosting, external scripts, API keys, or remote image dependencies.

## Preview locally

Open `index.html` in a modern browser, or run:

```sh
python -m http.server 8080
```

Then visit `http://localhost:8080/`.

## Maintain the portfolio

- `index.html` — page copy, navigation, project cards, gallery and contact information.
- `assets/styles.css` — responsive layout, typography and colour palette.
- `assets/portfolio.js` — category filters and project detail dialogs; update the `cases` object when adding a project.
- `assets/images/` — artwork and application screenshots; use appropriately licensed, web-ready images with accurate alt text.

When adding a project card, choose its space-separated `data-category` values from `analysis`, `web`, `enterprise`, and `cartography`. Match its case study link's `data-detail` to a key in the `cases` object in `assets/portfolio.js`. If the card includes artwork, give its image a matching `data-art` value and set the case's `img` property to that value. The project counter updates automatically from the rendered cards.

## Image credits and project resources

The artwork and screenshots used here are from Melanie van Enter's existing project repositories. Their original data, software and other contributor credits remain in the linked source repositories:

- [Ruamāhanga River, Meteorite Finds, and NZ Power Lines](https://github.com/mvanenter/mvanenter)
- [RiverFreedom](https://github.com/mvanenter/RiverFreedom)
- [Raindrop](https://github.com/mvanenter/Raindrop)
- [NZ to Scale](https://github.com/mvanenter/NZ-to-Scale)

New artwork previews were reduced to a maximum 2,000 px dimension and encoded as WebP for website performance, without cropping or altering the mapping. See the website’s Artwork, geographic data and source credits disclosure and [CREDITS.md](CREDITS.md) for attribution. Original high-resolution editions remain in the project repositories.

Case studies link to source documentation and describe limitations where known. The Invisible Ocean is an independent noncommercial research project.

## Review before publication

This proposed redesign was prepared for review on a separate branch. Do not merge or change the Pages deployment source until Melanie approves the design and project content. The gallery now contains web-ready versions of the original published artworks. The CV is intentionally not included: it is available on request. Confirm the site copy and external live endpoints before publication.

The current site remains on the original live branch until explicitly approved.
