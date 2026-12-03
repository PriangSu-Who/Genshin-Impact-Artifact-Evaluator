# Genshin Impact 5-Star Artifact Evaluator

A single-page, browser-based tool for evaluating Genshin Impact 5-star artifacts, planning upgrades, and reviewing equipped builds. The app runs from `index.html`; no build step or server-side account is required.

> **Quick tip:** Start with **New Artifact (+0)** for a fresh drop, or **Leveled (+4 to +20)** for one you have already upgraded.

## Features

- Evaluate artifact Crit Value (CV), useful Roll Value (RV), and substat roll validity.
- Respect 5-star artifact substat roll tiers when checking possible rolls.
- Preview upgrade outcomes through +20, including an upgrade planner and roll simulator.
- Review character build presets, recommended artifact sets, main stats, and build planning details.
- Save artifacts and compare pieces side by side.
- Import equipped artifacts from a Genshin Optimizer (GOOD) JSON export.
- Add custom characters and choose a light or dark theme.

## Quick tutorial

1. **Choose a character.** Select a character preset near the top of the page, or keep the default if you only want a general artifact check. The preset helps tailor useful-substat and build recommendations.
2. **Choose the artifact workflow.** Select **New Artifact (+0)** for a fresh piece, or **Leveled (+4 to +20)** for an artifact that already has upgrades. Choose its slot, main stat, set, and whether it started with three or four substats when those controls are shown.
3. **Enter its substats.** For each of the four substat rows, choose the stat and enter its displayed value. Use the row controls to adjust values, and mark useful stats as appropriate. The page updates the evaluation as you edit.
4. **Read the result.** Review CV, useful RV, roll-validity feedback, and the character/build context. For a fresh artifact, the +4 preview and CV odds can help decide whether to keep leveling it.
5. **Plan or simulate upgrades.** For a leveled piece with remaining upgrades, use the upgrade planner or enable the roll simulator to preview possible outcomes up to +20. Simulation is a preview; apply it to the editor only when you want to use those projected values.
6. **Save and compare.** Save a piece to the character build or artifact inventory, then use the comparison tools to weigh candidates. Work is autosaved in this browser's local storage.

**Already have your artifacts in Genshin Optimizer?** Choose **Import GOOD**, paste or select a GOOD JSON export, then choose a character to import. Only equipped 5-star artifacts with recognized slots are imported; the dialog reports skipped or duplicate entries. Review the imported build before relying on its evaluation.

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
