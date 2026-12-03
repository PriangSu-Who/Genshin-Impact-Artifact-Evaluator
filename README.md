# Genshin Impact 5-Star Artifact Evaluator

A single-page, browser-based tool for evaluating Genshin Impact 5-star artifacts, planning upgrades, and reviewing equipped builds. The app runs from `index.html`; no build step or server-side account is required.

## Features

- Evaluate artifact Crit Value (CV), useful Roll Value (RV), and substat roll validity.
- Respect 5-star artifact substat roll tiers when checking possible rolls.
- Preview upgrade outcomes through +20, including an upgrade planner and roll simulator.
- Review character build presets, recommended artifact sets, main stats, and build planning details.
- Save artifacts and compare pieces side by side.
- Import equipped artifacts from a Genshin Optimizer (GOOD) JSON export.
- Add custom characters and choose a light or dark theme.

## Run locally

1. Download or clone this repository.
2. Open `index.html` directly in a modern browser, or serve the project directory with any static-file server.
3. Use the controls in the page to select a character and artifact, enter its stats, and review the evaluation or upgrade preview.

Some browser features may behave differently when opening a file directly (`file://`). If local persistence or browser security restrictions cause problems, serve the folder over localhost instead.

## Publish with GitHub Pages

This is a static site and does not require a build pipeline:

1. Push the repository to GitHub.
2. In the repository, open **Settings → Pages**.
3. Choose **Deploy from a branch**, select the branch to publish and its root (`/`) folder, then save.
4. Open the Pages URL GitHub provides; it serves `index.html` as the site entry point.

## Browser storage and privacy

The app stores preferences and working data in the browser's `localStorage`, scoped to the site origin (and browser profile). This includes artifact/build data, drafts, custom characters, and the theme preference. Data is not synchronized between browsers or devices and is not included in the repository. Clearing site data, using private browsing, or changing the origin (for example, from `file://` to a GitHub Pages URL) can make previously saved data unavailable. Export or otherwise back up important data before clearing browser storage. GOOD JSON import reads the file/pasted content in the page; imported data is saved locally by the app.

The page also loads Tailwind CSS and the Inter font from external CDNs, so those presentation resources require network access; the app's HTML is hosted as a static file.

## Quick visual check

The app has a built-in light/dark theme toggle in the header. Switch themes and check the artifact form, result cards, comparison panels, upgrade planner, and GOOD import dialog at both desktop and narrow/mobile widths. Interactive controls should remain readable and keyboard focus should be visible in either theme.

## Basic regression checks

There is no package manager or automated test runner configured. When changing calculator behavior, manually verify 5-star roll validation and a +20 upgrade preview in the browser, then confirm saved data survives a reload. GOOD imports should be checked with both a typical equipped-artifact export and an export containing unequipped or repeated character/slot entries; the import dialog reports entries it skips or replaces.

## Credits & Attributions

- **Theorycrafting & build references:** Character build recommendations and artifact evaluation benchmarks are inspired by community theorycrafting from [KeqingMains (KQM)](https://keqingmains.com/) and [Genshin-Build](https://genshin-builds.com/).
- **GOOD JSON format:** Compatible with the Genshin Open Object Description (GOOD) import standard created by [Genshin Optimizer](https://frzyc.github.io/genshin-optimizer/).
- **UI & typography:** Styled with [Tailwind CSS](https://tailwindcss.com/) (MIT License) and the [Inter](https://rsms.me/inter/) typeface (SIL Open Font License 1.1).
- **Disclaimer:** *Genshin Impact*, character names, and artifact names are trademarks of Cognosphere Pte. Ltd. / HoYoverse. This is an independent fan-made utility and is not affiliated with or endorsed by HoYoverse.
