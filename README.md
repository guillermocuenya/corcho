# 📌 Corcho

> Self-hosted collaborative boards (Padlet-style) for teachers who manage many courses — share by link or QR, replicate a board across classes in one click.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white) ![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=white) ![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white) ![Netlify Functions](https://img.shields.io/badge/Netlify%20Functions-00C7B7?style=flat-square&logo=netlify&logoColor=white) ![Netlify Blobs](https://img.shields.io/badge/Netlify%20Blobs-00C7B7?style=flat-square&logo=netlify&logoColor=white) ![Leaflet](https://img.shields.io/badge/Leaflet-199900?style=flat-square&logo=leaflet&logoColor=white)

![Corcho](docs/screenshot.png)

## Overview
Commercial board tools limit free boards and don't handle "the same activity for 4 divisions" well. Corcho groups boards by course, lets students post **without an account**, and runs for free on Netlify with **no external database**.

## Key features
- **Courses & replication**: replicate a board (with or without posts) into several courses, or clone a whole course.
- **7 board layouts**: wall, grid, stream, columns with drag & drop, free canvas with zoom, timeline and map (Leaflet + place search).
- **Rich posts**: formatted text, auto-compressed images (paste or phone camera), link previews, embeds (YouTube, Vimeo, Spotify, Google Docs/Slides/Forms, Canva, Genially, Wordwall), **audio recording**, **freehand drawing**, files/PDF and **polls**.
- **Interaction**: configurable reactions, comments, pinning and grading.
- **Teacher control**: moderation queue, read-only lock, anonymous posting, hidden authors.
- **Extras**: live updates, presentation mode, giant QR for the projector, CSV export, print to PDF, 12 templates (brainstorm, KWL, exit ticket, retro…), 16 backgrounds, light/dark mode.

## Architecture
```
public/                       static frontend, no build step
  js/core.js                  shared domain logic (rules, templates, operations)
  js/api.js                   client: Netlify backend or automatic local demo mode
  js/app.js                   UI
netlify/functions/api.mjs     REST API + storage on Netlify Blobs (atomic writes)
dev/server.mjs                local server with in-memory Blobs mock
```
Limits enforced server-side: 5 MB per file, 800 posts per board.

## Run locally
```bash
npm install
npm run local      # http://localhost:8888 — real API with in-memory storage
```

## Deploy
Netlify from Git — `netlify.toml` sets `public/` and the functions folder; Blobs needs no setup.

📘 Detailed guide (Spanish): [docs/GUIA.md](docs/GUIA.md)

---

## Author

**Guillermo Cuenya** — Senior QA Automation Engineer / SDET · Telecommunications Engineer  
[LinkedIn](https://www.linkedin.com/in/guillermoadriancuenya/) · [GitHub](https://github.com/guillermocuenya) · [Portfolio](https://guillermocuenya.github.io)
