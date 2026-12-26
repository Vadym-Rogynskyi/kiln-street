# Kiln Street

A neighborhood pottery studio. Throw a pot on the page, then book a real-looking wheel for Tuesday night.

**Live site:** https://vadym-rogynskyi.github.io/kiln-street/

![Screenshot of Kiln Street](cover.jpg)

> This is a design concept. The company, its products and its prices are fictional, and nothing here takes payment.

## What it does

- Spin and shape a pot by dragging, with glaze and stripes
- Week of classes with a floor plan where you pick your wheel
- Live kiln showing the firing curve hour by hour
- Your pot saved to the studio shelf
- Works by touch

## How it is built

Plain HTML, CSS and JavaScript with no framework, no build step and no tracking. Fonts are open source and hosted in this repository. To run it locally, serve the folder (for example `python3 -m http.server`) and open `index.html`.

| File | Purpose |
| --- | --- |
| `index.html` | Page structure and text |
| `style.css` | Layout, type and color |
| `app.js` | All the behaviour specific to this site |
| `kit.js` | Small helper functions |

Built by Vadym Rogynskyi with Claude.
