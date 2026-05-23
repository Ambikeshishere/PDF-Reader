# 📄 PDF Text Reader

Extract text from PDFs and read them in a clean, customizable format — no more pinching and zooming on mobile.

## Features

- **Text Extraction** — Extracts text from PDF pages using PDF.js
- **Font Size Control** — Adjust text size from 12px to 40px (buttons + slider)
- **Font Family** — Toggle between Sans, Serif, and Monospace
- **Line Spacing** — Switch between 1.5, 1.8, and 2.2 line heights
- **Dark / Light Theme** — Eye-friendly dark mode, persists preference
- **Page Navigation** — Previous/Next buttons, scroll tracking, keyboard arrows
- **Reading Stats** — Word count, character count, estimated reading time
- **Reading Progress** — Gradient progress bar at the top
- **Drag & Drop** — Upload PDFs by dragging or browsing
- **Sample PDF** — One-click load of "Attention Is All You Need" (arXiv)
- **Mobile Optimized** — Touch-friendly, responsive layout

## Usage

1. Open `pdf-reader.html` in any browser
2. Drop a PDF or click "Open Sample PDF"
3. Adjust font size / font family / spacing using the toolbar
4. Navigate pages with buttons, scroll, or arrow keys

```
open pdf-reader.html
```

## How It Works

PDF.js reads the PDF and extracts individual text items with their positions. A reconstruction algorithm groups items into lines, detects paragraph boundaries, and reassembles flowing text. Post-processing fixes common PDF issues like missing spaces after punctuation and camelCase word merges.

## Tech

- [PDF.js](https://mozilla.github.io/pdf.js/) — PDF rendering
- Vanilla HTML / CSS / JS — no frameworks, no build step, one file

## Notes

- Scanned/image-based PDFs (no embedded text) will not work — they require OCR.
- File is processed entirely in-browser; nothing is uploaded to any server.
