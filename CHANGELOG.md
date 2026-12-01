# Changelog

## v0.1.0-preview.3

- Register the missing gameplay callback behind a reported match crash and four additional callbacks found in the executable.
- Shorten the pitching prompts and the lineup editor's Pitchers tab. Reflow the English control preset descriptions to fit their panels.
- Open the game log folder from the standalone launcher and print the release version in each new game log.
- Clear a previous RecompLauncher setup marker before checking the game folder again.

## v0.1.0-preview.2

RecompLauncher support. The game, the English patch and the save format are unchanged from preview.1.

- `recomplauncher.json` at the top of the ZIP: [RecompLauncher](https://recomplauncher.com) checks your game folder, builds the English files and starts the game, with Language, Resolution and Rendering scale on its game page.
- New windowless launcher modes, used by RecompLauncher and available to scripts: `--prepare --game=FOLDER` and `--play --game=FOLDER`.
- Started by RecompLauncher, settings, saves, caches and the English files go in its data folder instead of `local/`. Run on its own, the launcher works exactly as before.

## v0.1.0-preview.1 — release draft

First Windows preview of Pro Yakyuu Spirits 3 Recomp.

- Windows execution through ReXGlue and Direct3D 12.
- English and original Japanese modes, with English selected by default in the launcher.
- Separate save profiles for each language.
- Broad English interface, gameplay, management and player-creation coverage.
- English for all 940 populated fields in the known 187-event Pennant resource.
- 2,098 localized interface labels across 263 atlases.
- Team-ID-specific compact names, bounded English text handling and improved player-name coverage.
- Original Japanese stadium presentation, logos and credits preserved.

Localization, rare mode paths and live layout verification remain in progress. See [known issues](docs/known-issues.md).
