<div align="center">
  <img src="assets/levele.svg" width="128" alt="Levele icon">
  <h1>Levele Native</h1>
  <p><strong>Local-first layered design studio for Arch Linux and Omarchy.</strong></p>
  <p>Real layers, smart snapping guides, multi-page documents, and PNG, PDF and GIF export in a single native binary. No account, no network, no telemetry.</p>

  <p>
    <img src="https://img.shields.io/badge/C%2B%2B-17-00599C?style=flat-square&logo=cplusplus&logoColor=white" alt="C++17">
    <img src="https://img.shields.io/badge/Qt%20Quick-6-41CD52?style=flat-square&logo=qt&logoColor=white" alt="Qt Quick 6">
    <img src="https://img.shields.io/badge/Arch%20%2F%20Omarchy-Wayland-1793D1?style=flat-square&logo=archlinux&logoColor=white" alt="Arch / Omarchy / Wayland">
    <img src="https://img.shields.io/badge/telemetry-none-4c8c6b?style=flat-square" alt="No telemetry">
    <img src="https://img.shields.io/badge/license-MIT-green?style=flat-square" alt="MIT">
  </p>
</div>

<p align="center"><img src="docs/screenshots/editor.png" width="900" alt="Levele editor with layers panel and canvas"></p>

## Try it

- Open a template: pick one of 15 built-in templates for social posts, stories, posters, pitch decks, resumes and portfolios.
- Draw a shape, drag a layer, snap it to a guide — then export a high-DPI PNG.
- Make a second page, reorder it in the page strip, export the document as a multi-page PDF.

## Install

Arch Linux / Omarchy. Dependencies:

```bash
sudo pacman -S qt6-base qt6-declarative qt6-svg
```

Then build and install to `~/.local`:

```bash
git clone https://github.com/nodaysidle/levele-native.git
cd levele-native
./bin/build    # release binary -> build/levele
./bin/install  # installs ~/.local/bin/levele, icons and desktop entry
```

No keys, no accounts, nothing to configure. Launch it from the Omarchy launcher or run `levele`.

Verify it works:

```bash
./bin/test     # offscreen self-test: templates, exports, geometry, theme contrast
```

## How it works

```text
Open a template, a preset size, or a blank canvas
  -> edit        layers, shapes, lines, text and images on a Qt Quick canvas
  -> arrange     drag-reorder layers and pages, snap to guides, undo/redo
  -> export      high-DPI PNG, multi-page PDF, or animated GIF — all offline
```

Saves are atomic (`QSaveFile`), exports run in the background, and the app reads your live Omarchy theme palette and Hyprland corner radius — no restart needed when you switch themes.

## Privacy

| | |
| --- | --- |
| Storage | Local files you choose; documents are yours |
| Account | None |
| Telemetry | None |
| Network | None — the app makes no network calls |
| Keys | None needed |

## Known limits

- Arch Linux / Omarchy only; other distributions are untested.
- No cloud sync or collaboration; your files stay on your machine.
- No releases published yet — install from source with `./bin/build` and `./bin/install`.

## Documentation

- [docs/HANDOFF.md](docs/HANDOFF.md) — current audit, remediation log, verification counts, install notes
- [docs/archive/HANDOFF.2026-11-18.prev.md](docs/archive/HANDOFF.2026-11-18.prev.md) — earlier architecture and build record

## License

[MIT](LICENSE) — Copyright (c) 2026 Levele contributors.
