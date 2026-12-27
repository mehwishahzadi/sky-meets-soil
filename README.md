# Jarvis

A personal research, learning and momentum tracker built for pursuing graduate study, fellowships and field-relevant opportunities in environmental science and climate research.

## Features

- Daily progress ring and streak tracking across two learning tracks (a climate-AI course and a remote sensing & GIS course)
- A curated research hub - PhDs, fellowships, assistantships, internships, jobs, conferences and free programmes in environmental science, climate, GIS and sustainability - with an application tracker
- Five custom colour themes, each with adjustable heading, body and accent fonts
- A built-in focus timer, a quiz generator, and an AI research assistant
- Installable as a Progressive Web App (works offline, adds a home-screen icon)

## Tech

A single self-contained HTML file — no build step, no backend, no dependencies beyond web fonts. All progress is stored locally in the browser; nothing is sent to a server.

## Note on the AI features

The chat assistant, the quiz generator and the deep-research tool call Claude directly, so they only work when this page is opened inside Claude's own artifact viewer. Hosted here on GitHub Pages (or anywhere else outside Claude), those three features turn themselves off gracefully - everything else (tracking, themes, the calendar, the timer) works exactly the same.

## Running it locally

Open `index.html` in any browser, or serve the folder with any static file server.

---
Built by Mehwish Shahzadi.
