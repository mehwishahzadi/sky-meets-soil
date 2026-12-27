# Jarvis — Design & Build Notes

This is a short write-up of how Jarvis came together: the brief, the decisions, and why it ended up looking and working the way it does. It's meant to sit alongside the app in this repo so the reasoning is visible, not just the result.

## The brief

Jarvis started as a personal tool: a way to stay disciplined on a specific set of goals (a climate-AI course, a remote sensing & GIS course, a daily PhD/fellowship/job-application habit, and tracking conferences) while working full time and teaching. It then grew into a small product in its own right — a case study in taking a rough personal tracker through several real design passes.

## Design process

The build went through a handful of distinct iterations, each driven by direct feedback:

1. **A plain checklist and calendar** — the first working version: daily tasks, a streak calendar, and calendar reminders.
2. **An illustrated, character-led theme** — a playful direction with a mascot and animated scenery, to make daily use feel rewarding.
3. **A colour and typography pass** — once the playful version felt too young for the context, the direction shifted to colour-led, editorial design: five custom palettes, a clear type hierarchy, and a deliberate move away from decoration toward colour and typography carrying the visual weight.
4. **An iconography audit** — icons were stripped out everywhere except where they're functionally necessary (bottom navigation and checkboxes), and a simple wordmark-style app icon replaced the illustrated one.

Each pass kept the same underlying data and logic; only the presentation layer changed. That separation — content and state on one side, theme and layout on the other — is what made several full visual rebuilds possible without losing any tracked progress.

## Key decisions

- **Colour system** — five original palettes (named *Morning Breeze, Chambray, Dusty Rose, Burgundy, Rosewood*), built from hand-picked colour swatches and used as swappable themes rather than a single fixed look.
- **Typography** — Outfit for headings, Manrope for body text, and Cormorant Garamond reserved in italic for quotes and signature moments, so the accent font stays special rather than overused.
- **Iconography** — a conscious minimum: icons only where they do real work (tab navigation, checkboxes). Everywhere else, colour, weight, and spacing do the job a label icon usually would.
- **Identity** — a single bold letterform as the app icon rather than an illustrated mark, aimed at reading as a considered product rather than a mascot-led app.
- **Progress at a glance** — one daily ring and a short status line on the home screen, instead of several competing stats fighting for attention.

## Tech

A single self-contained HTML file — no build step, no backend. It's installable as a Progressive Web App and stores all progress locally in the browser. The chat assistant, quiz generator, and deep-research tool are Claude-powered and only run inside Claude's own artifact viewer; everywhere else, including this GitHub Pages deployment, those three features switch off gracefully and the rest of the app is unaffected.

## Built with

Designed and built in collaboration with Claude (Anthropic), across many rounds of direction and feedback — the decisions above are mine; the implementation was AI-assisted.

— Mehwish Shahzadi
