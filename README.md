# handwriting-synthesis
**Synthesize handwriting using math instead of janky AI.**

(completely vibecoded btw)

---

## Project Wiki: Handwriting with MATH

**Why this exists:** Because I'm too lazy to write out my work on paper.

### The Logic
* **Coordinate Mapping:** Every stroke is a collection of high-precision $(x, y)$ vectors. This isn't a font, but rather it's a simulation of motion.
* **The Variant Lottery:** Having 130+ variants means the chance of two identical letters appearing in the same paragraph is less than if you had only one variant per character, which makes it actually look like handwriting.
* **The Recursive Loop:** The more you train, the more "Letter Trail" ghosts you create, allowing the model to understand the boundaries of your style without being rigid. (yap for "more variation the more you write")

### Practical Laziness Tips
* Use **High-Res PNG Export** to drop the final output directly into digital assignments. Or print them out I guess.
* Adjust **Word Spacing** to match your handwriting.

---

## How to Use
1. Open `index.html` in a browser. No install, no server, no build step. Switch modes with **Train / Type / Notes** at the top.
2. **Train:** draw the character shown, hit **Save & Next** (or press `Enter`). `Ctrl+Z` / `Ctrl+Y` undo and redo a stroke, `←`/`→` move between characters. **Next Set** starts another variant of the same character. The progress grid under the canvas shows which characters are done in the current set; click any cell to jump to it.
3. **Type:** type your text, pick a preset or tweak the sliders (sections collapse to keep things tidy; pick a blue or black pen under *Rendering*), then **Print / Save PDF** or **Export All Page PNGs**. **Reshuffle Variation** rolls new random variants and offsets. If a character has no glyph yet, click it in the warning to jump straight to training it.
4. **Notes:** a notebook-style workspace for worksheets, PDFs and documents with odd-shaped spaces. **Import** a PDF (every page) or a screenshot/photo, or start from blank pages.
   * **Tools** (top bar): **Text** (drag a box, or tap to add one), **Shape** (draw any outline; the text wraps to its edges line by line), **Pen**, **Highlighter**, **Eraser** (removes whole ink strokes), **Lasso** (select ink and boxes together, then move, duplicate or delete them) and **Hand**. Tap the active Pen, Highlighter or Eraser again for colors and sizes. Pen and highlighter strokes are **smoothed** as you write (like Notability), removing hand and digitizer jitter while keeping letter shapes. Adjust or turn it off with the **Smoothing** slider in the same popover. Shortcuts: `T` `S` `P` `M` `E` `L` `H`, hold `Space` to scroll.
   * Selecting a text box opens its editor next to it: text, text size (**Fixed** at the size you set, **Shrink to fit** when it doesn't fit, or **Fill** the shape), **Weight** (stroke thickness, relative to Type), alignment and padding. New boxes start with the settings of the box you last adjusted. Boxes turn red if the text doesn't fit.
   * Pages scroll continuously; the **thumbnail** sidebar jumps between them and adds blank pages. **Undo/redo** everything with the toolbar, `Ctrl+Z` / `Ctrl+Shift+Z`, or a two-finger tap.
   * **Touch:** the canvas handles its own gestures, so the browser won't zoom or scroll: one finger draws, two fingers scroll and pinch-zoom. The first time you use an Apple Pencil or other stylus, fingers switch to scrolling only (change this in the Export menu). Tablets and phones open Notes full screen.
   * **Export PDF** writes handwriting and ink as **vector paths**, so they stay sharp at any zoom. With a PDF loaded and *Handwriting on the document* selected, they are added to your **original** PDF, which keeps its own selectable text (password-protected PDFs fall back to rendered pages). **Export PNG** saves the current page at 300 DPI (transparent, on white, or on the document); **Print** prints every page.
   * PDF support loads [pdf.js](https://mozilla.github.io/pdf.js/) and [pdf-lib](https://pdf-lib.js.org/) from cdn.jsdelivr.net the first time it is used, so that needs an internet connection; everything else works offline. The document is kept in the browser (IndexedDB) across reloads. Handwriting spacing, ink and variation come from Type.
5. Your model, text and settings are saved in the browser automatically. Use **Export handwriting model** in the **⋯** menu (top right) to keep a backup or move it to another device, and **Import handwriting model…** to load one, either replacing your model or merging it in as extra sets.

### Install as an app (PWA)
Handwriting Studio is a Progressive Web App. When it's served over **https** (for example with GitHub Pages: repo **Settings → Pages → Deploy from branch → main**), you can install it:
* **iPad / iPhone (Safari):** Share → **Add to Home Screen**. It opens full screen with no browser bars.
* **Chrome / Edge (desktop or Android):** **⋯ → Install app** in Handwriting Studio, or the install icon in the address bar.

After the first visit it works **offline**: a service worker (`sw.js`) caches the app, and the PDF libraries once they've been downloaded. Updates are picked up automatically the next time you open it online. Installed apps ask the browser to keep their storage, so your model and notes aren't evicted. Opening `index.html` straight from disk still works; it just can't be installed.

---

## Technical Overview
This project avoids traditional neural network synthesis in favor of direct vector path manipulation. Each glyph is stored as the raw pen strokes (point lists relative to a baseline), not as an image. At render time the strokes are smoothed with quadratic curves and drawn onto 300 DPI US Letter canvases, with a random variant chosen per character plus optional per-letter or per-word offsets, baseline drift and a pencil/graphite texture. Randomness is seeded, so the same text and settings always produce the same pages until you reshuffle.


Files: `index.html` (the whole app), `manifest.webmanifest` + `icons/` (app install metadata), `sw.js` (offline cache).
