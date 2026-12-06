# Genshin Impact Artifact & Build Planner

[![GitHub Pages](https://img.shields.io/badge/demo-GitHub%20Pages-222?logo=github)](https://priangsu-who.github.io/Genshin-Impact-Artifact-Evaluator/)

An independent, browser-based companion for Genshin Impact players. Evaluate artifacts, preview upgrades, compare character builds, and plan talent-book crafting—all in one place. Enter an artifact's details to see its Crit Value (CV), useful Roll Value (RV), possible substat rolls, and character-specific context. Import equipped artifacts from a Genshin Optimizer (GOOD) export to get started with your existing builds.

The app is a static website: there is no account or backend. Open the live [GitHub Pages app](https://priangsu-who.github.io/Genshin-Impact-Artifact-Evaluator/) or run `index.html` locally. Your saved data stays in your browser.

> **Quick tip:** Start with **New Artifact (+0)** for a fresh drop, or **Leveled (+4 to +20)** for one you have already upgraded.

**Remember:** The score is a guide—choose the piece that best fits your character and build.

## Features

- Evaluate artifact Crit Value (CV), useful Roll Value (RV), and substat roll validity.
- Respect 5-star artifact substat roll tiers when checking possible rolls.
- Preview upgrade outcomes through +20, including an upgrade planner and roll simulator.
- Review character build presets, recommended artifact sets, main stats, and build planning details.
- Save artifacts and compare pieces side by side.
- Import equipped artifacts from a Genshin Optimizer (GOOD) JSON export.
- Add custom characters and choose a light or dark theme.

## Getting started

1. Open the [live app](https://priangsu-who.github.io/Genshin-Impact-Artifact-Evaluator/) or follow [Run locally](#run-locally).
2. Select a character if you want character-specific recommendations. You can leave the default selection for a general artifact evaluation.
3. Choose **New Artifact (+0)** for a fresh artifact, or **Leveled (+4 to +20)** for one that has already been upgraded.
4. Choose the artifact slot, main stat, set, and starting substat count when prompted. Enter the artifact's four substats and their displayed values.
5. Review the evaluation and decide whether to save it, compare it with another piece, or plan an upgrade.

## Quick tutorial

1. **Choose a character.** Select a character preset near the top of the page. It tailors useful-substat and build recommendations. For a general check, keep the default.
2. **Choose the artifact workflow.** Select **New Artifact (+0)** for a fresh drop or **Leveled (+4 to +20)** for a piece that already has upgrades. Choose its slot, main stat, set, and whether it started with three or four substats when asked.
3. **Enter the artifact's stats.** Select each substat and enter the value shown in-game. The evaluation updates as you edit.
4. **Understand the result.** Check CV, useful RV, roll-validity feedback, and character/build context. For a fresh piece, the +4 preview and CV odds can help judge whether to continue investing.
5. **Plan upgrades if useful.** Use the upgrade planner or simulator to preview possible rolls up to +20. A simulation is only a preview; apply projected values to the editor only if you choose to.
6. **Save or compare.** Save artifacts to a character build or inventory, then use the comparison tools to compare candidates. Changes are automatically saved in this browser.

### Import artifacts from Genshin Optimizer

Export your data as GOOD JSON from Genshin Optimizer. In the app, choose **Import GOOD**, provide the JSON file or its contents as prompted, and select the character to import. The importer accepts equipped 5-star artifacts with recognized slots; it reports entries it skips or duplicates. Review the imported build and its artifact values after import.

## Run locally

1. Download or clone this repository.
2. Open `index.html` in a modern browser. Alternatively, serve the repository folder with any static-file server and open its local URL.
3. Follow [Getting started](#getting-started) to enter and evaluate an artifact.

Opening the file directly (`file://`) is the quickest option. If the browser restricts local storage or another feature, serve the folder over localhost instead. Tailwind CSS and Inter are loaded from external CDNs, so an internet connection is needed for the intended styling and typography.

## Deploy with GitHub Pages

This is a static site: publish the repository's root from the `main` branch in **Settings → Pages**, or use the repository's configured Pages workflow if one is added later. Once deployed, the app is available at the Pages URL; no backend, secrets, or build step are needed. Changes pushed to the publishing source become public, so review the diff before publishing.

## Project structure

- `index.html` — complete app: UI, data, styles, and browser-side logic.
- `README.md` — setup, feature, storage, and attribution notes.
- `.gitignore` — excludes common local OS/editor files.

## Browser storage and privacy

The app stores preferences and working data in the browser's `localStorage`, scoped to the site origin (and browser profile). This includes artifact/build data, drafts, custom characters, and the theme preference. Data is not synchronized between browsers or devices and is not included in the repository. Clearing site data, using private browsing, or changing the origin (for example, from `file://` to a GitHub Pages URL) can make previously saved data unavailable. Export or otherwise back up important data before clearing browser storage. GOOD JSON import reads the file/pasted content in the page; imported data is saved locally by the app.

The app uses different storage for each browser profile and site origin. For example, data saved while running the local file may not appear on the GitHub Pages site. Private browsing and clearing site data can remove saved information. Export or otherwise back up anything important before clearing browser data. Imported GOOD data is handled in the page and saved locally; it is not uploaded to an app account.

## Quick visual check

The app has a built-in light/dark theme toggle in the header. Switch themes and check the artifact form, result cards, comparison panels, upgrade planner, and GOOD import dialog at both desktop and narrow/mobile widths. Interactive controls should remain readable and keyboard focus should be visible in either theme.

## Basic regression checks

There is no package manager or automated test runner configured. When changing calculator behavior, manually verify 5-star roll validation and a +20 upgrade preview in the browser, then confirm saved data survives a reload. GOOD imports should be checked with both a typical equipped-artifact export and an export containing unequipped or repeated character/slot entries; the import dialog reports entries it skips or replaces.

## Credits & Attributions

- **Theorycrafting & build references:** Character build recommendations and artifact evaluation benchmarks are inspired by community theorycrafting from [KeqingMains (KQM)](https://keqingmains.com/) and [Genshin-Build](https://genshin-builds.com/).
- **GOOD JSON format:** Compatible with the Genshin Open Object Description (GOOD) import standard created by [Genshin Optimizer](https://frzyc.github.io/genshin-optimizer/).
- **UI & typography:** Styled with [Tailwind CSS](https://tailwindcss.com/) (MIT License) and the [Inter](https://rsms.me/inter/) typeface (SIL Open Font License 1.1).
- **Disclaimer:** *Genshin Impact*, character names, and artifact names are trademarks of Cognosphere Pte. Ltd. / HoYoverse. This is an independent fan-made utility and is not affiliated with or endorsed by HoYoverse.
