# Changelog

## 1.1.2 — 2027-01-01

### Fixed

- A damaged project can no longer make the plug-in read outside its memory: a saved state whose bytes are not valid UTF-8 (for example a damaged header) is now refused before it is read, and the plug-in keeps its settings. Normal projects load exactly as before.

### Documentation

- Windows: the README and the Release notes now say that the Microsoft Visual C++ Redistributable (x64), version 14.44 or newer, must be installed (free, not included in the plug-in); without it the plug-in may not appear in your DAW.

## 1.1.1 — 2026-12-30

### New

- About window: a "Support me on Ko-fi" button below the YouTube link opens the author's Ko-fi page in your web browser. The plug-in does not connect to the internet itself.

### Changed

- The "Battery Mod High" and "Battery Mod Low" factory presets have a quieter NOISE: 18 dB lower (-76.3 dB and -80.0 dB instead of -58.3 dB and -62.0 dB). Their other settings are unchanged, and projects that already use them keep their own saved values.

## 1.1.0 — 2026-12-05

### New

- Presets: you can keep your presets in folders (up to 3 levels). The factory presets now sit in a "Factory" sub-menu of the list, and the menu has the same actions as E-minent 310: Save as, Save, Move to, Delete, and New / Rename / Move / Delete folder. A preset name is unique in the whole tree.
- Your existing presets and projects load as before. A project remembers the loaded preset by its name and its folder: if the preset was moved since, it is found again by its name.

### Changed

- The download zips now contain `CHANGELOG.txt`, `LICENSE.txt` and the user guide as `README.pdf` (instead of `CHANGELOG.md`, `LICENSE` and `README.md`), so that any text editor or PDF reader opens them.

### Fixed

- A damaged or hostile project or preset file can no longer crash the host: a document nested more than 16 levels deep is refused (the plug-in keeps its settings; a refused preset shows as unreadable). Normal projects and presets load exactly as before.

## 1.0.5 — 2026-11-24

### New

- Resizable window: drag the bottom-right corner to make the plug-in smaller or larger (from 60 % to 120 % of the usual size, proportions kept; the host can resize it too), and double-click the corner to go back to 100 %. The size is saved with the project and kept when you open or close MORE STONES. The top bar (preset list and LVL IN / LVL OUT) is not resized: it keeps its size and only gets shorter when the window is too narrow for it.
- About window: new layout, set in a typeface built into the plug-in so it looks the same everywhere.

## 1.0.2 — 2026-11-16
- T.O.S now also works while the host transport is stopped (for example when playing live): the LFO waits at its start position until the first sound, instead of running freely.

## 1.0.1 — 2026-11-05
- A complete redesign of the look, built with Blender: the three skins (Raw Alu, Warm Red and Cold Blue) are now richer, more realistic 3D renders.

## 1.0.0 — Initial release
- First public release of PetitCaillou: four-stage phaser, VST3 for Windows, AU and VST3 for macOS.
