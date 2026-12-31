# Countdown

**One goal. One deadline.**

Countdown is a desktop-oriented browser application for focused work. Set a goal and a deadline, watch the time remaining, and reflect on your progress when the countdown ends.

## Features

- Goal and deadline setup with date and time selection
- Live countdown with days, hours, minutes and seconds
- Goal completion and deadline expiry feedback
- Neumorphic interface with a red hourglass identity

## Run locally

This repository includes the compiled, ready-to-deploy browser version of Countdown. No build step is required to preview these files.

From the repository root, run:

```sh
python3 -m http.server 8000
```

Then open `http://localhost:8000` in a desktop browser. Serve the files from the web root; opening `index.html` directly is not supported by this build.

## Deploy

The supplied static files can be hosted on Netlify or another static host with the repository root as the publish directory. The app uses root-relative asset paths.

## Project structure

- `index.html` — application entry point
- `assets/` — compiled JavaScript, CSS and visual assets
- `favicon.png` — browser icon
- `credits.txt` — supplied icon attribution
- `docs/` — existing design documentation and decision log

The editable source project (React components and build configuration) is not included in this deployment export.

## Credits

See [credits.txt](credits.txt) for the supplied icon attribution.
