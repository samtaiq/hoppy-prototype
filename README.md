# Hoppy — Rabbit Feeder Companion App

Interactive mobile UI prototype for a rabbit smart-feeder companion app.

**Live preview:** https://samtaiq.github.io/hoppy-prototype/

## What it is
A single self-contained HTML file — SF Pro Display fonts and photos are embedded as base64, so it opens with zero external assets.

## Screens
- Launch (boot animation, tap to skip)
- Home — rabbit hero card, feed CTA, today's timeline
- Schedule — weekly feeding plan + smart suggestion
- Live — live camera, talk / snapshot / play / feed, climate (auto temperature + air quality)
- Growth — weight chart, milestones, journal, highlights
- Profile — user card, device, settings
- Subpages — feeding reminders, family sharing, account, journal entry

## Interactions
Tappable tab bar, feed flow (bottom sheet stepper → confirm), subpage navigation, live controls, fan-speed chips.

## Run locally
Open `index.html` in any browser, or serve it:
`python -m http.server` then visit `http://localhost:8000`.
