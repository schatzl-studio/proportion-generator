# Proportion Generator

The proportion generator is a tool to randomly create recursive sections in a plane up to a certain depth.  
© 2018, SCHATZL Fine Furniture

---

## Features

- **Random recursive subdivision** — splits a rectangular plane into sections using golden ratio or halving cuts, up to a configurable depth
- **Bilingual** — full German/English interface, toggled via a DE · EN switch in the top-right corner; default is German
- **Aspect ratio presets** — Golden ratio (φ), square (1:1), and half (1:2), with a lockable width/height axis
- **Custom format** — enter any width and height to define the canvas proportions
- **Adjustable depth** — control recursion from 2 to 6 levels
- **Adjustable line weight** — scale stroke thickness for screen or print
- **Mirror** — reflect the current composition horizontally or vertically
- **Auto mode** — generate new compositions at a set interval (1–30 seconds)
- **Back** — step through the last 10 generated compositions
- **Export** — save as high-resolution PNG or SVG (minimum 2048 px on the short side)
- **Zero dependencies** — single `.html` file, no build step, no framework
- **Responsive** — adapts to mobile and desktop; logo docks to top-left on large screens

## Usage

Open `proportions.html` directly in any modern browser — no server required.

1. Choose a **format preset** (φ Golden / 1:1 / 1:2) or enter custom width × height values
2. Set the **recursion depth** and **line weight** with the sliders
3. Press **Neu / New** to generate a composition
4. Use **↔ Spiegeln / ↔ Mirror** and **↕ Spiegeln / ↕ Mirror** to reflect the result
5. Press **← Zurück / ← Back** to return to a previous composition
6. Export as **PNG** or **SVG** — on Chrome/Edge you will be prompted to choose a save directory; other browsers trigger a standard download
7. Toggle the **DE · EN** switch in the top-right corner to change language

### Controls reference

| Control              | DE                  | EN                        |
|----------------------|---------------------|---------------------------|
| φ Golden / 1:1 / 1:2 | Format-Voreinstellung| Aspect ratio preset       |
| B / W button         | Breite sperren      | Lock width axis           |
| H button             | Höhe sperren        | Lock height axis          |
| Tiefe / Depth        | Rekursionstiefe 2–6 | Recursion depth 2–6       |
| Linie / Line         | Linienstärke 1–6    | Stroke weight 1–6         |
| Neu / New            | Neue Komposition    | Generate new composition  |
| ← Zurück / ← Back   | Vorherige anzeigen  | Step back (up to 10)      |
| Auto                 | Automatisch neu     | Auto-generate on interval |
| ↔ / ↕ Spiegeln/Mirror| Horizontal/vertikal | Mirror H / V              |
| PNG / SVG            | Export ≥ 2048 px    | Export ≥ 2048 px          |

## How it works

Each subdivision pass randomly decides whether to split a rectangle horizontally or vertically, biased by the current aspect ratio. Splits land at the golden ratio point (65% probability) or at the midpoint. With a 12% chance a rectangle is passed to the next depth level without splitting, creating occasional larger undivided areas.

## Browser support

Any evergreen browser (Chrome, Firefox, Safari, Edge) with JavaScript.  
Directory-based saving (without download dialogs) requires the File System Access API, available in Chrome and Edge.

## License

MIT License

Copyright (c) 2018 SCHATZL Fine Furniture

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL SCHATZL FINE FURNITURE BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

---

*SCHATZL Fine Furniture — [schatzl.studio](https://schatzl.studio)*
