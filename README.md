# PDF & Image Tools

A lightweight, browser-based toolkit to convert multiple PDFs to PNG/JPG, resize images, compress PDF file size, and upscale blurry PDFs into sharper HD documents.

> **100% Client-Side & Private:** All files are processed directly inside your browser. Nothing is uploaded to any server.

## Features

### 1. PDF to PNG/JPG & Image Resizer
- Batch upload **multiple PDF files** and/or **PNG, JPG, WebP images** at the same time.
- Export as **PNG** (lossless, with optional transparent background) or **JPG** (smaller file size, with quality slider from 20% to 100%).
- Flexible resolution controls:
  - **Downscale:** quick presets for `25%`, `50%`, and `75%`.
  - **Original:** `100%` native resolution.
  - **Upscale:** quick presets for `150%`, `200% (2x HD)`, `300% (3x Super)`, and `400% (4x Ultra)`.
  - Precision slider (`25%` to `400%`) and fixed **Target Width (px)** mode with automatic aspect ratio lock.
- Select individual pages visually or filter by page range (for example, `1, 3-5`).
- Progressive downscaling for crisp small images and optional auto-sharpening when upscaling PNG/JPG images.

### 2. Compress PDF (Reduce File Size)
- Reduce the size of one or multiple PDF files in a single batch.
- Three quick presets (**Maximum**, **Balanced**, **Light**) plus manual quality and DPI sliders.
- Optional **Grayscale** mode to dramatically shrink scanned documents and forms.
- Displays before-and-after file size comparison with savings percentage.

### 3. Upscale PDF Resolution (HD)
- Increase PDF pixel density up to **400% (288 DPI)** while preserving exact physical page size for printing.
- Includes **Unsharp Mask** edge sharpening and optional text contrast boost to clean up dull backgrounds on scanned or repeatedly forwarded PDFs.
- Choose between **HD JPG (95%)** or **Lossless PNG** internal encoding, with instant **Page 1 Preview**.

### Easy Downloads
- Download outputs individually or bundle everything into one archive with **Download All (ZIP)**.

## Usage

### Option 1: Live Web App (GitHub Pages)
Open the hosted link in any desktop or mobile browser:

```text
https://<your-github-username>.github.io/pdf-and-image-tools/
```

*(Replace `<your-github-username>` with your GitHub username after enabling GitHub Pages.)*

### Option 2: Run Locally
1. Download or clone this repository.
2. Double-click `index.html` to open it in Chrome, Edge, or Firefox.
3. No Node.js, Python, or local server is required (an internet connection is only needed to load the browser libraries from CDN).

## Built With
- HTML5, CSS3, and Vanilla JavaScript (single-file application)
- [PDF.js](https://mozilla.github.io/pdf.js/) for rendering PDF pages in the browser
- [pdf-lib](https://pdf-lib.js.org/) for building compressed and HD PDF outputs
- [JSZip](https://stuk.github.io/jszip/) for batch ZIP downloads

## License
Distributed under the [MIT License](./LICENSE).
