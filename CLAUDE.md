# CLAUDE.md

Notes for working on Undersign with Claude.

## What this is

Undersign is a single-file app for making HTML email signatures. The whole app is `index.html`. It is published with GitHub Pages from the `main` branch, root folder: https://francescoversari87-pixel.github.io/undersign/

## Rules

### One file, no build

- Keep the app in `index.html`. No build step, no bundler, no package manager.
- No external dependencies: no CDN scripts, no web fonts, no remote images. Use system fonts only.

### Email-safe signature HTML

The HTML that the app copies into mail apps must stay email-safe:

- Layout with tables only.
- Inline styles only. No CSS classes, no `<style>` blocks.
- No images (logos are built from HTML and text).
- No external resources of any kind.

### No personal data in the repo

- The repo uses sample data only: "Alex Martin", `+41 00 000 00 00`, `alex.martin@example.com`.
- The owner's real details live only in their own settings file, never in the repo. Never commit them, not even in tests or screenshots.
- There is a private copy of the app (a Claude artifact) with real data. It is not part of this repo. Do not try to sync with it.
- Commit author: `Francesco Versari <francescoversari87-pixel@users.noreply.github.com>`. Never use a personal email address in commits or files.

### Stored data and compatibility

- User data is saved in `localStorage` under the key `undersign-v1`.
- The settings file (Markdown with a JSON block) uses `"app": "fv-email-signatures"`. Files saved by older versions must stay importable. If the format changes, add migration code in the import function; never drop support for an older format.

### Writing style

- Plain, simple English in the app, README and CHANGELOG.
- No em dashes or long dashes.

## Checklist for every change

1. Bump `VERSION` in `index.html` using semantic versioning (patch for fixes, minor for new features, major for breaking changes).
2. Add an entry to `CHANGELOG.md` with the new version and date.
3. Test in Chromium with Playwright:
   - No console errors.
   - Every page renders at 1440 px and 390 px wide (all signature sets, Your details, App settings, Save & import, How to install).
   - The copy buttons work (Copy signature, Copy text, Copy HTML).
4. If the look changed, update the screenshots in `docs/` (Playwright, 1440x900, 2x scale, resized to 1600 px wide, sample data only).
5. Commit, push, tag `vX.Y.Z`, and create a GitHub release with the CHANGELOG entry as notes.
