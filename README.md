# A S Kretik — CV & Portfolio

Personal CV and portfolio site for **A S Kretik**, B.Tech in Mathematics and Computing at the
Indian Institute of Science. Built from the source CV as part of UMC301.

**Live:** https://askretik.github.io

## What's here

| File | Purpose |
|---|---|
| `index.html` | The entire site — markup, inline Tailwind config, inline JS, and the portrait embedded as a data URI |
| `ASKretik_CV.pdf` | The source CV, and the target of the site's **CV** button |
| `parse.md` | The CV parsed into structured content, with a machine-readable JSON block |
| `design.md` | Design specification — palette, typography, layout map, interactivity, animations |
| `spec.md` | Build requirements and acceptance criteria |
| `plan.md` | Project plan and a record of each revision round |
| `GoodPhoto.jpg` | Source portrait (the site embeds it, so this file is not fetched at runtime) |

## Running it locally

No build step, no dependencies to install:

```bash
open index.html
```

Tailwind and KaTeX load from CDN, so an internet connection is needed for styling and for the one
LaTeX expression. The portrait is embedded in the HTML and always renders.

## Stack

Raw HTML5 · Tailwind CSS (Play CDN) · vanilla JavaScript · KaTeX · GitHub Pages
