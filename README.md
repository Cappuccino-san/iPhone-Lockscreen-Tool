# iPhone Lockscreen Tool

[![CI](https://github.com/Cappuccino-san/iPhone-Lockscreen-Tool/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Cappuccino-san/iPhone-Lockscreen-Tool/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/Cappuccino-san/iPhone-Lockscreen-Tool)](https://github.com/Cappuccino-san/iPhone-Lockscreen-Tool/releases)
[![HTML5](https://img.shields.io/badge/HTML5-Single--File-E34F26?logo=html5&logoColor=white)](./iphone-lockscreen-tool.html)
[![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?logo=javascript&logoColor=black)](./iphone-lockscreen-tool.html)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)

A zero-build, 100% client-side browser tool for resizing screenshots, anime stills, and photos to exact iPhone lockscreen dimensions without cropping guesswork. It supports **Fill**, **Balanced**, **Extend**, and **Fit** modes, automatic black-bar trimming, batch ZIP export with sequential fallback, and built-in on-device self-tests. Everything runs locally in your browser with zero uploads.

## Key Systems / Features

- **4 Framing Modes:**
  - **Fill** — Edge-to-edge crop with no empty space.
  - **Balanced** — Scales the image to 62% screen height by default (adjustable) with minimal top/bottom fills.
  - **Extend** — Mirrors the scene above and below to fill the screen without blur bands.
  - **Fit** — Keeps the entire image visible with a blurred background fill.
- **Automatic Black-Bar Trimming:** Detects and strips baked-in pillarbox and letterbox bars before resizing.
- **Interactive Reframing:** Drag the phone preview to reposition the crop, or use arrow keys (`Shift` for larger steps) on desktop.
- **14 iPhone Presets:** Defaults to iPhone 14 (`1170 × 2532`) with 13 additional iPhone resolutions.
- **Batch Processing & Export:** Preserves upload order, exports single native-resolution JPGs, or bundles 2+ images into a ZIP archive (with automatic sequential download fallback).

## Quick Start / Installation

No build step or dependencies required:

1. Download or clone the repository:
   ```bash
   git clone https://github.com/Cappuccino-san/iPhone-Lockscreen-Tool.git
   ```
2. Open [`iphone-lockscreen-tool.html`](./iphone-lockscreen-tool.html) in any modern browser (on iOS, open from Files/Safari or add to your Home Screen).
3. Drop in one or more images (JPG, PNG, WebP), pick your iPhone model and framing mode, reframe if needed, and download.

## Verification / Testing

- **On-Device Self-Check:** Click **Run tests** beneath the download controls in `iphone-lockscreen-tool.html` to verify export dimensions, black-bar trim detection, all four rendering modes, full-size JPG generation, safe/unique filenames, and batch download behavior.
- **CI Pipeline:** [`.github/workflows/ci.yml`](./.github/workflows/ci.yml) validates required repository files, HTML structure, and inline JavaScript syntax on every push and pull request to `main`.

## Latest Release Highlights

- **v1.0.0:** Initial portfolio release with single-file zero-build architecture, 14 iPhone presets, 4 framing modes, automatic black-bar trimming, batch ZIP export, built-in self-tests, and GitHub CI/governance.

## Roadmap

- [ ] Additional iPhone & iPad aspect-ratio presets
- [ ] Optional PNG / WebP export format selector
- [ ] Custom safe-area overlay toggle for lockscreen clock and widgets
