# React + PDFKit — Complete Guide (Beginner → Advanced)

> A practical, example-driven guide to using **PDFKit** in React apps and Node backends. This document covers from the basics (creating a simple PDF) to advanced topics (fonts, images, tables, performance, streaming, plugins, and deployment). Every section includes runnable code examples and notes on browser vs server usage.

---

## Table of contents

1. # Introduction
2. # Installation & environment options
3. # Core PDFKit concepts
4. # PDFKit in Node (server-side) — quick examples
5. # PDFKit in the browser + React — practical examples
6. # Layout: pages, margins, coordinates, and styles
7. # Text: fonts, alignment, wrapping, measuring
8. # Images and binary data (base64, blobs, remote images)
9. # Vector drawings, shapes, and paths
10. # Tables (manual & plugins)
11. # Headers, footers, and page numbering
12. # Links, bookmarks, outlines, and annotations
13. # Streams, memory, and performance tips
14. # Plugins & ecosystem (pdfkit-table, fontkit, blob-stream)
15. # Advanced: forms, attachments, encryption, compression
16. # Testing, debugging & deployment
17. # Comparisons & when to choose PDFKit
18. # Appendix: Common PDFKit API cheatsheet

---

# 1. Introduction

PDFKit is a flexible PDF generation library for Node and also usable in browsers (with a bundled/browser build). It exposes drawing primitives (text, images, shapes), page control, metadata, and streaming output. When building React apps you commonly use PDFKit in two ways:

- **Server-side**: Generate PDFs on the server (Node/Express) and send them to the client.
- **Client-side**: Generate PDFs in the browser and present them (preview, download) using a stream-to-blob approach.

This guide focuses on both paths and shows how to integrate PDF generation into React workflows.

---

# 2. Installation & environment options

## Node (server)

```bash
npm install pdfkit
# optionally helpful extras for fonts/images/tables
npm install blob-stream fontkit pdfkit-table
```

## Browser + React

PDFKit was designed for Node but can run in the browser using the bundled standalone build (or a bundler config). Two common approaches:

1. Use a browser-ready bundle shipped with some `pdfkit` packages: `import PDFDocument from 'pdfkit/js/pdfkit.standalone';`
2. Use `browserify` / webpack shims in older setups. Modern CRA, Vite, and Next.js can use the standalone file.

Also install `blob-stream` in the browser to convert PDFKit output to a downloadable blob.

```bash
npm install pdfkit blob-stream
```

> Note: bundling PDFKit into a browser app increases bundle size. For very large PDFs or heavy processing prefer server-side generation.

---

# 3. Core PDFKit concepts

- **PDFDocument** — the primary object. You write to it (text, images, shapes) and then call `doc.end()`.
- **Stream** — PDFKit writes to a stream (Node `fs` stream`, `res` in Express, or `blob-stream` in browsers).
- **Pages & coordinates** — default unit is points (1 point = 1/72 inch). Origin (0,0) at top-left.
- **Graphics state stack** — `save()` and `restore()` let you isolate transforms/styles.

---

# 4. PDFKit in Node (server-side) — quick examples

## Express route that streams a PDF to the browser

```js
// server/pdfRoutes.js (Node/Express)
const express = require('express');
const PDFDocument = require('pdfkit');
const router = express.Router();

router.get('/invoice', (req, res) => {
  const doc = new PDFDocument({ size: 'A4', margin: 50 });

  res.setHeader('Content-Type', 'application/pdf');
  res.setHeader('Content-Disposition', 'attachment; filename=invoice.pdf');

  // pipe document to HTTP response
  doc.pipe(res);

  // add content
  doc.fontSize(20).text('Invoice', { align: 'center' });
  doc.moveDown();
  doc.fontSize(12).text('Bill To: Example Company\nAddress line', { align: 'left' });

  // finalize
  doc.end();
});

module.exports = router;
```

### Notes
- Streaming directly to `res` is memory efficient.
- You can also pipe to `fs.createWriteStream('./file.pdf')` for file saving.

---

# 5. PDFKit in the browser + React — practical examples

## 5.1 Simple React example: create & download PDF

This example uses the browser-friendly build and `blob-stream`.

```jsx
// src/utils/generatePdf.js
import PDFDocument from 'pdfkit/js/pdfkit.standalone';
import blobStream from 'blob-stream';

export function generateSimplePdf() {
  const doc = new PDFDocument({ size: 'A4', margin: 40 });
  const stream = doc.pipe(blobStream());

  doc.fontSize(20).text('Hello from PDFKit + React', { align: 'center' });
  doc.moveDown();
  doc.fontSize(12).text('Generated on: ' + new Date().toLocaleString());

  // Draw a rectangle
  doc.rect(50, 150, 200, 100).stroke();

  doc.end();

  stream.on('finish', () => {
    // stream.toBlobURL available in blob-stream
    const url = stream.toBlobURL('application/pdf');

    // trigger download
    const a = document.createElement('a');
    a.href = url;
    a.download = 'example.pdf';
    a.click();
  });
}

// Usage in a React component
import React from 'react';
import { generateSimplePdf } from './utils/generatePdf';

export default function PdfButton() {
  return <button onClick={generateSimplePdf}>Download PDF</button>;
}
```

### Browser build import note

If your bundler can't find `pdfkit/js/pdfkit.standalone`, install `pdfkit` and reference the file directly from `node_modules/pdfkit/js/pdfkit.standalone.js` or copy it to your `public` folder and `import` it. For create-react-app often a path like:

```js
import PDFDocument from 'pdfkit/js/pdfkit.standalone';
```

works when configured correctly.

## 5.2 React hook with preview (URL to blob)

```jsx
import React, { useState } from 'react';
import PDFDocument from 'pdfkit/js/pdfkit.standalone';
import blobStream from 'blob-stream';

function usePdfPreview() {
  const [url, setUrl] = useState(null);

  function createPreview() {
    const doc = new PDFDocument({ size: 'A4', margin: 50 });
    const stream = doc.pipe(blobStream());

    doc.fontSize(16).text('Preview PDF', { align: 'left' });
    doc.end();

    stream.on('finish', () => setUrl(stream.toBlobURL('application/pdf')));
  }

  return { url, createPreview };
}

export default function PdfPreviewer() {
  const { url, createPreview } = usePdfPreview();

  return (
    <div>
      <button onClick={createPreview}>Create Preview</button>
      {url && <iframe title="preview" src={url} width="100%" height={600} />}
    </div>
  );
}
```

---

# 6. Layout: pages, margins, coordinates, and styles

- Default page size: `Letter`. Use `size: 'A4'` or `size: [width, height]` to set custom sizes (points).
- Coordinates: `(x, y)` with origin at top-left.
- `margin` applied to each page; for fine control use absolute coordinates.
- Add a page with `doc.addPage({ size: 'A4' })`.

```js
const doc = new PDFDocument({ size: 'A4', margin: 50 });
doc.addPage({ size: [595.28, 841.89] }); // explicit points for A4
```

---

# 7. Text: fonts, alignment, wrapping, measuring

## Register & use fonts

```js
// Node or browser (if fonts are accessible)
doc.registerFont('Roboto', '/path/to/Roboto-Regular.ttf');
doc.font('Roboto').fontSize(12).text('Sample text');
```

## Inline options

```js
doc.text('This is left aligned', { align: 'left' });
doc.text('Center!', 100, 200, { align: 'center', width: 300 });
```

## Wrapping & width

`doc.text` automatically wraps text if you give a `width` option. Use `height` and `ellipsis` in some implementations (or manually truncate).

## Measuring text width (to create columns)

PDFKit exposes `doc.widthOfString(string, {options})` and `doc.heightOfString(string, {options})` — use these to perform precise layout and column wrapping.

```js
const w = doc.widthOfString('Hello world', { font: 'Roboto', size: 12 });
```

---

# 8. Images and binary data (base64, blobs, remote images)

PDFKit accepts images as file paths (Node) or as Buffers / base64 data (both envs). In browsers use blobs/ArrayBuffers.

```js
// Node
doc.image('/path/to/photo.jpg', x, y, { width: 200 });

// Browser — if you have a base64 data URL or ArrayBuffer
doc.image(imageData, x, y, { width: 200 });
```

### Notes
- Large images increase PDF size and memory usage — resize before embedding when possible.
- For images hosted remotely, fetch them as ArrayBuffer and pass into pdfkit, rather than passing remote URL directly.

---

# 9. Vector drawings, shapes, and paths

Basic shape API examples:

```js
// rectangle
doc.rect(50, 50, 200, 100).fillAndStroke('#EEEEEE', '#000000');

// circle / ellipse via ellipse
doc.ellipse(300, 300, 50, 80).fill('#FF0000');

// paths
doc.moveTo(100, 100).lineTo(200, 100).lineTo(200, 200).closePath().stroke();

// bezier
doc.moveTo(100, 300).bezierCurveTo(150, 350, 200, 250, 250, 300).stroke();

// graphics state
doc.save();
// apply transforms
// doc.rotate(45, { origin: [x,y] })
doc.restore();
```

> Use `save()` / `restore()` to avoid leaking styles or transforms.

---

# 10. Tables (manual & plugins)

PDFKit doesn't provide a built-in complex table engine — you'll either implement tables manually (lines + text + measured widths) or use community plugins such as `pdfkit-table`.

## Manual approach (simple table)

1. Measure column widths.
2. Draw row backgrounds, borders using `rect()` and `stroke()`.
3. Use `doc.text` with `width` and `height` options to place cell content.

```js
function drawRow(doc, y, row, colWidths, rowHeight) {
  let x = 50;
  row.forEach((cell, i) => {
    doc.rect(x, y, colWidths[i], rowHeight).stroke();
    doc.text(cell, x + 4, y + 4, { width: colWidths[i] - 8, height: rowHeight - 8 });
    x += colWidths[i];
  });
}
```

## Using `pdfkit-table` (plugin)

```js
// conceptual example — plugin usage may differ by version
const PDFTable = require('pdfkit-table');
const doc = new PDFDocument();

// prepare rows and columns then call plugin
// doc.table({ headers, rows }, { prepareHeader, prepareRow });
```

Plugins can handle pagination, automatic row wrapping, and header repetition on page breaks.

---

# 11. Headers, footers, and page numbering

Common pattern: loop through pages or track page index while generating content. A simple technique is to create a function to render header/footer and call it for every page (use `pageAdded` tracking or call `addPage` manually then add header/footer).

```js
let pageNumber = 0;
function addPageWithHeader(doc) {
  doc.addPage();
  pageNumber += 1;
  doc.fontSize(9).text(`Page ${pageNumber}`, doc.page.width - 100, doc.page.height - 50);
}
```

For dynamic content you may need to buffer content generation or render headers as you add pages.

---

# 12. Links, bookmarks, outlines, and annotations

- `link(x, y, w, h, url)` — create clickable link areas.

```js
doc.text('Open AI website', 100, 100);
doc.link(100, 100, 200, 20, 'https://openai.com');
```

- Bookmarks / outlines: PDFKit supports document outlines (bookmarks) through `doc.outline` or similar APIs depending on version. You can create top-level outline entries to appear in PDF viewers.

> Because plugin APIs and method names for outlines/bookmarks sometimes vary across versions, check your installed `pdfkit` docs if you rely heavily on outlines.

---

# 13. Streams, memory, and performance tips

- **Server-side** pipe to response or disk to avoid holding full PDF in RAM.
- **Browser**: small PDFs okay client-side; for very large docs, generate on server.
- Use buffered streaming for large resources (images) and reuse fonts rather than registering repeatedly.
- Avoid embedding extremely large images — consider scaling and compressing first.

---

# 14. Plugins & ecosystem

- **blob-stream** — commonly used in browsers to convert PDFKit output to a Blob/URL.
- **pdfkit-table** — community plugin for tables.
- **fontkit** — advanced font support if you need OpenType features.

Example: `blob-stream` usage (already shown in examples).

---

# 15. Advanced: forms, attachments, encryption, compression

PDFKit core is focused on drawing primitives. For PDF forms (AcroForms), attachments, or encryption, you may need additional libraries or low-level manipulations. Some tasks are achievable with PDFKit's low-level APIs; other tasks might be easier with specialized PDF libraries.

- **Forms**: PDFKit has limited direct support for interactive AcroForms — consider a library dedicated to forms if you need full interactive filling in PDF viewers.
- **Encryption**: Not always supported natively in older PDFKit versions — you may post-process the PDF or use server-side tools to encrypt.

---

# 16. Testing, debugging & deployment

- Generate small sample PDFs during development.
- Use logging around `doc.end()` to catch stream errors.
- Validate output in major PDF viewers (Chrome PDF viewer, Adobe Acrobat) — viewers sometimes differ in rendering.
- For serverless environments (e.g., AWS Lambda) ensure native fonts are accessible or bundle fonts with your function.

---

# 17. Comparisons & when to choose PDFKit

- **PDFKit** — great for programmatic PDFs with precise layout and drawing primitives. Good for invoices, reports, charts (drawn manually), stamps, and low-level control.
- **@react-pdf/renderer** — React-style components that produce PDFs. Better if you prefer a React declarative approach.
- **Puppeteer / Playwright (HTML→PDF)** — when converting complex HTML/CSS to PDF (e.g., full web page fidelity).

Choose PDFKit if you need fine-grained vector control, charts drawn programmatically, or streamed server-side generation.

---

# 18. Appendix: Common PDFKit API cheatsheet

A compact list of popular functions and short notes (check your installed version for exact signatures):

- `new PDFDocument([options])` — create a document.
- `doc.pipe(outputStream)` — pipe PDF output.
- `doc.end()` — finalize PDF.
- `doc.addPage([options])` — add a new page.
- `doc.font(pathOrName)`, `doc.registerFont(name, path)` — fonts.
- `doc.fontSize(size)` — set font size.
- `doc.text(string, x?, y?, options?)` — write text; supports `width`, `align`, `continued`.
- `doc.image(src, x?, y?, options?)` — draw image, accepts buffer/base64/path.
- `doc.rect(x, y, w, h)` — rectangle path; chain `.fill()`, `.stroke()` or `.fillAndStroke()`.
- `doc.moveTo(x, y).lineTo(x, y).stroke()` — draw lines.
- `doc.save()` / `doc.restore()` — graphics state.
- `doc.scale(x, y)` / `doc.rotate(angle, { origin: [x,y] })` — transforms.
- `doc.widthOfString(string, options)` / `doc.heightOfString(string, options)` — measuring text.
- `doc.link(x, y, w, h, url)` — add URL link.
- `doc.info` — metadata like `Title`, `Author`, `Subject`.

---



