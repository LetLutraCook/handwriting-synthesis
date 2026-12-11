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
1. Open `index.html` in a browser. No install, no server, no build step.
2. **Training Mode:** draw the character shown, hit **Save & Next** (or press `Enter`). `Ctrl+Z` / `Ctrl+Y` undo and redo a stroke, `←`/`→` move between characters. **Next Set** starts another variant of the same character. The progress grid under the canvas shows which characters are done in the current set; click any cell to jump to it.
3. **Typing Mode:** type your text, pick a preset or tweak the sliders (sections collapse to keep things tidy; pick a blue or black pen under *Rendering*), then **Print / Save PDF** or **Export All Page PNGs**. **Reshuffle Variation** rolls new random variants and offsets. If a character has no glyph yet, click it in the warning to jump straight to training it.
4. **Layout Mode:** for worksheets and documents with odd-shaped spaces. Optionally load the **Document** to write on, either a **PDF** (every page, each with its own boxes) or a screenshot or photo. Then draw text boxes where your writing should go:
   * **Rectangle** boxes for normal blanks, or **Freehand** outlines around any shape; text wraps to the shape's edges line by line.
   * Each box can **Shrink to fit**, **Fill the shape** (grow or shrink), or use a **Fixed size**, with left/center/right alignment and inner padding. Boxes turn red if the text doesn't fit.
   * Select a box to move it, or resize it with its corner handles. `Delete` removes it, `Ctrl+D` duplicates it, and `V` / `R` / `F` / `H` switch tools.
   * On touch screens the canvas handles its own gestures, so the browser won't zoom or scroll the page: one finger draws, two fingers pan and pinch-zoom. Tick *Fingers only pan & zoom* to draw only with Apple Pencil or another stylus. On desktop, scroll to pan, `Ctrl`+scroll to zoom, hold `Space` to pan.
   * **Export PDF** writes the handwriting as **vector paths**, so it stays sharp at any zoom and files stay small. With a PDF loaded and *Handwriting on the document* selected, the handwriting is added to your **original** PDF, which keeps its own selectable text and vectors (password-protected PDFs fall back to rendered pages).
   * **PNG** exports the current page at 300 DPI as transparent handwriting (lines up exactly over the document), handwriting on white, or handwriting on the document. **Print** prints every page. Without a PDF you can add and delete blank pages. Page Up / Page Down switch pages.
   * PDF support loads [pdf.js](https://mozilla.github.io/pdf.js/) and [pdf-lib](https://pdf-lib.js.org/) from cdn.jsdelivr.net the first time it is used, so that needs an internet connection; everything else works offline. The loaded document is kept in the browser (IndexedDB) across reloads.
   * Spacing, ink and variation settings come from Typing Mode.
5. Your model, text and settings are saved in the browser automatically. Use **Export Model** to keep a backup or move it to another device, and **Import Model** to load one, either replacing your model or merging it in as extra sets.

---

## Technical Overview
This project avoids traditional neural network synthesis in favor of direct vector path manipulation. Each glyph is stored as the raw pen strokes (point lists relative to a baseline), not as an image. At render time the strokes are smoothed with quadratic curves and drawn onto 300 DPI US Letter canvases, with a random variant chosen per character plus optional per-letter or per-word offsets, baseline drift and a pencil/graphite texture. Randomness is seeded, so the same text and settings always produce the same pages until you reshuffle.
