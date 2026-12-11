# Ayva's House

A cozy life-sim learning game for a 5-year-old. She makes her character, walks around her house and yard, keeps her character happy, and plays short learning games (counting, letters, reading, colors, shapes, animal sounds, telling time, music, how plants grow). Stars she earns buy decorations, and a sticker book tracks every game she has tried.

**Play:** https://virajjjoshi.github.io/ayvas-house/

## For grown-ups

- **Saving:** progress saves by itself in the browser on that device, with a backup copy. Add it to the home screen (iPad/iPhone: Share → Add to Home Screen) so it plays full screen, works offline, and the browser keeps the save.
- **Grown-ups panel:** on the title screen, press and hold **⚙️ Grown-ups**. From there you can:
  - pick the voice and speed
  - turn music on or off
  - save or load a backup file (to move her progress to another device)
  - erase progress and start over
- **Best voice:** the game uses the device's built-in speech. On iPad/iPhone, download a better voice under Settings → Accessibility → Spoken Content → Voices → English (look for "Enhanced" or "Premium", e.g. Ava or Samantha), then choose it in the Grown-ups panel.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole game (HTML, CSS and JavaScript in one file) |
| `sw.js` | Offline support; bump `VERSION` on every release so devices pick up the update |
| `manifest.webmanifest`, `icons/` | Home-screen app settings and icons |
| `fonts/fredoka-latin.woff2` | Fredoka font (SIL Open Font License), self-hosted so it works offline |

## Releasing a change

1. Edit `index.html`.
2. Bump `VERSION` in `sw.js`.
3. Commit and push to `main`. GitHub Pages serves the root of `main`.

Test hooks are only exposed when the URL has `?test`.
