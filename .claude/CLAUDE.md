# Aurora MP3

Obsidian desktop plugin that plays local music in a sidebar player. Vanilla JavaScript, no dependencies.

## Layout
- `src/*.js` and `src/*.css` are the source. Edit these, not `dist/`.
- `build.py` concatenates the JS files (order matters) into `dist/main.js` and the CSS into `dist/styles.css`. Run `python3 build.py`.
- `manifest.json` and `versions.json` must be updated together when the version changes.

## Constraints
- `isDesktopOnly` is true. Don't use mobile-incompatible APIs without a plan.
- The "what's playing" feature is Windows-only.

## Before finishing a change
- Run `python3 build.py` and check that it succeeds.
- Keep the README feature list accurate.
