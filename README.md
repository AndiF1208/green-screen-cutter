# Green Screen Cutter

[![CI](https://github.com/AndiF1208/green-screen-cutter/actions/workflows/ci.yml/badge.svg)](https://github.com/AndiF1208/green-screen-cutter/actions/workflows/ci.yml)

**Green Screen Cutter is a free, single-file batch green screen remover for people with many still images on a flat green background, such as sprites, game assets, product shots, stickers and renders.** Instead of cutting out each image by hand, you remove the pure green (`#00FF00`) background from up to 100 images in one run, right in your browser, and save the results as PNGs or one ZIP file. Your images are not uploaded.

```bash
curl -fLo green-screen-cutter.html https://raw.githubusercontent.com/AndiF1208/green-screen-cutter/main/index.html
```

Then open `green-screen-cutter.html` in your browser, or use the **live demo: https://andif1208.github.io/green-screen-cutter/**

## Features

- **Batch processing:** up to 100 images per run (PNG, JPG, WebP and any other image format your browser can decode).
- **Adjustable tolerance:** the cut radius around `#00FF00`, from the exact color only (0) up to 160 for anti-aliased green. Edge softness can still fade colors just outside that radius.
- **Soft edges:** an edge-softness slider (0–80) fades alpha smoothly instead of leaving hard, jagged edges.
- **Green spill removal:** reduces green tint on soft edges and on kept pixels whose green exceeds both red and blue by more than 6, so it can also affect green-tinted areas of the subject.
- **PNG export:** 8-bit RGBA, optional Adam7 interlacing.
- **Download all as ZIP:** one click, with numbered file names and a custom prefix.
- **Private and offline:** one HTML file with no dependencies, no network requests, no tracking.
- Respects EXIF orientation and `prefers-reduced-motion`.

## Usage

1. Open the [live demo](https://andif1208.github.io/green-screen-cutter/) or open `green-screen-cutter.html` locally in your browser.
2. Drop images on the drop zone or click / tap it to choose files.
3. Set **Tolerance**, **Edge softness** and **Remove green spill**.
4. Click **Process**, then download individual PNGs (↓) or **Download all as ZIP**.
5. To start a new batch, reload the page (files you add are appended to the current list).

## How it works

For every pixel, the tool measures the Euclidean RGB distance to pure green `(0, 255, 0)`:

- If the distance is **≤ tolerance**, the pixel becomes fully transparent.
- If it lies within **tolerance + edge softness**, alpha is scaled linearly by how far the pixel is from the cut (soft edge). When spill removal is on, the green channel is also blended towards `max(red, blue)`.
- On all other green-dominant pixels, with spill removal on, the green channel is clamped to `max(red, blue)` when it exceeds it by more than 6.

The result is encoded by a small built-in PNG encoder (filter type None, deflate via the browser's `CompressionStream`; in browsers without it, PNGs are still valid but stored uncompressed). A minimal STORE-only ZIP writer bundles the files. Both are written in plain JavaScript inside `index.html`.

## Run locally

The downloaded file runs in any modern browser, with no build step and no server. It also works without an internet connection.

## Privacy

All processing happens locally in your browser using the Canvas API. The page makes no network requests, uses no cookies and has no analytics.

## FAQ

### How do I remove the green screen from many images at once?

Drop up to 100 images on the page, click **Process**, then **Download all as ZIP**. All images in a run use the same settings. Reload the page to start a new batch.

### How do I turn a green screen image into a transparent PNG?

Load the image, click **Process**, and download the PNG. Pixels within **Tolerance** of `#00FF00` become fully transparent, and **Edge softness** fades pixels just beyond that range. Darker or uneven green can stay opaque. Raise **Tolerance** to remove more of it. The input can be any image format your browser can decode, typically PNG, JPG/JPEG, and WebP.

### Can I use it without uploading my images?

Yes. Images are read and processed only in your browser tab and never leave your device.

### How do I get rid of green edges or halos?

For anti-aliased edges or slightly uneven green, raise the tolerance, add edge softness and keep "Remove green spill" on. For perfectly flat `#00FF00` backgrounds, a tolerance of 0–10 is enough. Spill removal can also change the color of green parts of the subject.

### Can I process sprites in bulk?

Yes, if they are on a flat `#00FF00` background. Each file keeps its original pixel size; the tool does not crop sprites or pack them into a sprite sheet.

### Does it work offline, and is it open source?

Yes. Open the downloaded `green-screen-cutter.html` from disk. It needs no internet connection. Green Screen Cutter is open source under the MIT license and free for personal and commercial use.

### Can it remove blue screens, white backgrounds or video backgrounds?

No. It handles still images only, and the key color is fixed to pure green `#00FF00`. For another flat color, change the target color in the `keyOut` function and turn off "Remove green spill", which only handles green.

### Why are green parts of my subject also removed?

A color key cannot tell green in the subject from green in the background. Pixels close to `#00FF00` are removed wherever they are. Lower the tolerance or avoid pure green in the subject.

## License

[MIT](LICENSE)
