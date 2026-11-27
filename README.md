# PDF to Word — offline converter

Convert PDF files into editable Microsoft Word documents (**.docx**) right in your browser. Nothing is uploaded: the whole app is a single HTML file that works without an internet connection.

**[▶ Try it online](https://instantsolverlab.github.io/pdf2word/)** · or download `index.html` and open it on your own computer, completely offline.

---

## Features

- **Fully offline and private.** All processing happens on your device. The page makes no network requests, so you can disconnect from the internet and it still works.
- **One file, no install.** Double-click the HTML file to open it in your browser. No server, no account, no extensions.
- **Keeps the look of the original.** Fonts, sizes, bold, italic, colours, superscripts and subscripts, links, alignment, indents, bullets, columns and tables are rebuilt as real Word formatting.
- **Keeps page setup.** Page sizes and orientation are preserved, including documents that mix portrait and landscape pages.
- **Keeps pictures and graphics.** Photos, logos, drawings, lines and shading are carried over as images.
- **Built-in OCR.** Scanned PDFs are read with Tesseract OCR running in the browser, so the text becomes editable. Seven languages are included: English, French, German, Spanish, Italian, Portuguese and Dutch.
- **Editable rotated text.** Sideways or angled text becomes rotated text boxes you can edit in Word.
- **Three layout modes** to suit different documents (see below).
- **Batch conversion.** Drop in several PDFs at once and download them one by one or all together.
- **Password-protected PDFs** are supported; you are asked for the password.
- **Page ranges** such as `1-3, 7` let you convert only part of a document.

## How to use

1. Open `pdf-to-word.html` in a current browser (Chrome, Edge, Firefox or Safari).
2. Choose a layout mode.
3. Drop one or more PDF files onto the page, or click to choose them.
4. Click **Download .docx** when each file is done.

Under **More options** you can set picture quality, page range, OCR languages, the font used for recognised text, and how scanned pages are handled.

## Layout modes

| Mode | Best for | How it behaves in Word |
|---|---|---|
| **Flowing document** (default) | Reports, letters, articles, anything you want to rewrite | Real paragraphs, columns and tables. Text re-wraps and pushes the rest of the page down as you type, like a normal Word file. |
| **Text boxes** | Brochures, forms, slides, complex layouts | Each block of text sits in its own text box exactly where it was. Text re-wraps inside each box. |
| **Exact lines** | Small fixes where the page must look identical | Every line is pinned in place. Closest visual copy, but awkward for larger edits. |

## What to expect

A PDF does not store paragraphs or tables, only positioned characters and graphics. This tool reconstructs the structure, so results are usually very close to the original, but it is worth checking the converted document, especially for dense or unusual layouts.

**Becomes editable text:** normal text, rotated text, and text recognised by OCR on scanned pages.

**Stays as a picture:** photos and drawings, table borders and shading (placed behind the rebuilt table), mathematical formulas, and vertical East Asian text.

### Known limitations

- **Fonts:** fonts embedded in a PDF cannot be copied into a .docx. Word uses the fonts installed on your computer; missing ones are replaced with Arial, Times New Roman or Courier New (this can be turned off).
- **OCR accuracy** depends on scan quality. OCR cannot detect the typeface or italics, so you choose the font for recognised text. Sideways scans are not rotated automatically. Always proofread OCR pages; the app tells you which pages were recognised.
- **Tables** are rebuilt as borderless Word tables with the original lines and shading as a picture behind them, so the grid does not move if you add rows.
- **Older Chinese, Japanese and Korean PDFs** that rely on predefined character maps (CMaps) are not supported.
- Some converted files open in Word's **Compatibility Mode**. This is deliberate: it keeps justified text breaking at the same places as in the PDF.

## Browser support

Any current version of Chrome, Edge, Firefox or Safari. OCR needs WebAssembly SIMD, which all of these support. The file is about 20 MB, almost all of it OCR language data; the app itself opens in under a second.

## How it works

1. **[pdf.js](https://mozilla.github.io/pdf.js/)** renders each page. A small hook in its text drawing code records every character (position, font, size, colour, rotation) instead of painting it.
2. Whatever is left on the page (photos, drawings, lines, shading) is cut into images.
3. Pages with no usable text are passed to **[Tesseract.js](https://github.com/naptha/tesseract.js)** for OCR. The recognised words are removed from the scan image and become text.
4. The characters are grouped into lines, columns, table rows and paragraphs, and written out as a Word document (Office Open XML), packaged as a .docx entirely in the browser.

## Building from source

The single HTML file is generated from a small set of source files:

| File | Purpose |
|---|---|
| `src/app.html` | User interface and OCR wiring |
| `src/core.js` | Conversion engine (text capture, layout analysis, .docx writer) |
| `build.mjs` | Patches and bundles pdf.js, embeds the OCR engine and language data, and inlines everything into one file |

```bash
npm install
node build.mjs     # writes dist/pdf-to-word.html
```

Requires Node.js 18 or later. Dependencies: `pdfjs-dist` 4.10.38, `tesseract.js` 5, `tesseract.js-core` 5, `@tesseract.js-data/*` language packs, and `esbuild`.

### Adding or removing OCR languages

Each language adds roughly 1–4 MB. Edit the `OCR_LANGS` list in `build.mjs` and the `LANGS` table in `src/app.html`, install the matching `@tesseract.js-data/<code>` package, and rebuild. A build with no OCR languages is under 3 MB.

## Privacy

Your files are read by your browser and never leave your device. There is no server, no analytics and no tracking.

## Contributing

Bug reports and pull requests are welcome. If a PDF converts badly, please open an issue describing what went wrong and, if you can share it, attach a sample PDF that shows the problem (with any private content removed).

## License

This application is released under the **MIT License**. See [LICENSE](LICENSE).

It bundles the following open-source components, each under its own licence:

| Component | Licence |
|---|---|
| [pdf.js](https://github.com/mozilla/pdf.js) © Mozilla Foundation (with two small hooks added) | Apache License 2.0 |
| [Tesseract.js](https://github.com/naptha/tesseract.js) and [tesseract.js-core](https://github.com/naptha/tesseract.js-core) | Apache License 2.0 |
| [Tesseract](https://github.com/tesseract-ocr/tesseract) language data (tessdata) | Apache License 2.0 |

A copy of the Apache License 2.0 is available at <https://www.apache.org/licenses/LICENSE-2.0>.
