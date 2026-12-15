# Green Screen Cutter

[![CI](https://github.com/AndiF1208/green-screen-cutter/actions/workflows/ci.yml/badge.svg)](https://github.com/AndiF1208/green-screen-cutter/actions/workflows/ci.yml)

**Green Screen Cutter is a free, single-file web app that removes pure green (`#00FF00`) backgrounds from up to 100 images at once, right in your browser, and exports transparent PNGs or one ZIP file. Nothing is uploaded: your images never leave your device.**

**▶ Live demo: https://andif1208.github.io/green-screen-cutter/**

It is a batch chroma key tool for sprites, game assets, product shots, stickers and AI or 3D renders that were made on a flat green background.

## Features

- **Batch processing:** up to 100 images per run (PNG, JPG, WebP and any other image format your browser can decode).
- **Adjustable tolerance:** the cut radius around `#00FF00`, from the exact color only (0) up to 160 for anti-aliased green. Edge softness can still fade colors just outside that radius.
- **Soft edges:** an edge-softness slider (0–80) fades alpha smoothly instead of leaving hard, jagged edges.
- **Green spill removal:** reduces green tint on soft edges and on kept pixels whose green exceeds both red and blue by more than 6, so it can also affect green-tinted areas of the subject.
- **Transparent PNG export:** 8-bit RGBA, optional Adam7 interlacing.
- **Download all as ZIP:** one click, with numbered file names and a custom prefix.
- **Private and offline:** one HTML file with no dependencies, no network requests, no tracking.
- Respects EXIF orientation and `prefers-reduced-motion`.

## Usage

1. Open the [live demo](https://andif1208.github.io/green-screen-cutter/) or open `index.html` locally in your browser.
2. Drop images on the drop zone or click / tap it to choose files.
3. Set **Tolerance**, **Edge softness** and **Remove green spill**.
4. Click **Process**, then download individual transparent PNGs (↓) or **Download all as ZIP**.
5. To start a new batch, reload the page (files you add are appended to the current list).

## How it works

For every pixel, the tool measures the Euclidean RGB distance to pure green `(0, 255, 0)`:

- If the distance is **≤ tolerance**, the pixel becomes fully transparent.
- If it lies within **tolerance + edge softness**, alpha is scaled linearly by how far the pixel is from the cut (soft edge). When spill removal is on, the green channel is also blended towards `max(red, blue)`.
- On all other green-dominant pixels, with spill removal on, the green channel is clamped to `max(red, blue)` when it exceeds it by more than 6.

The result is encoded by a small built-in PNG encoder (filter type None, deflate via the browser's `CompressionStream`; in browsers without it, PNGs are still valid but stored uncompressed). A minimal STORE-only ZIP writer bundles the files. Both are written in plain JavaScript inside `index.html`.

## Run locally

Download `index.html` and open it in any modern browser. There is no build step, no install and no server. It also works without an internet connection.

## Privacy

All processing happens locally in your browser using the Canvas API. The page makes no network requests, uses no cookies and has no analytics.

## FAQ

**Is Green Screen Cutter free?**
Yes. It is open source under the MIT license and free for personal and commercial use.

**Are my images uploaded anywhere?**
No. Images are read and processed only in your browser tab and never leave your device.

**Which image formats are supported?**
Input: any image format your browser can decode, typically PNG, JPG/JPEG and WebP. Output: transparent PNG, as single files or one ZIP.

**Can it remove a blue screen or other background colors?**
Not out of the box. The key color is fixed to pure green `#00FF00`. Because it is a single file, you can change the target color in the `keyOut` function.

**Why are green parts of my subject also removed?**
A color key cannot tell green in the subject from green in the background. Pixels close to `#00FF00` are removed wherever they are. Lower the tolerance or avoid pure green in the subject.

**Which settings should I use?**
For perfectly flat `#00FF00` backgrounds, a tolerance of 0–10 is enough. For anti-aliased edges or slightly uneven green, raise the tolerance, add edge softness and keep "Remove green spill" on.

**Does it work offline?**
Yes. Save `index.html` and open it from disk; it needs no internet connection.

## License

[MIT](LICENSE)
