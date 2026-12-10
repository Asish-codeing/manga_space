# Sumi — Manga Studio

A drawing studio for manga pages, built with Next.js, React and TypeScript.

## Features

- Drawing tools: ink pen, brush, pencil, eraser, screentone, line, frame, circle, fill, focus lines, speech bubbles, hand (pan).
- Pen pressure support on a tablet.
- Manga panel layouts (read right to left). Art clips inside the panels.
- Layers with visibility and opacity. Four layers start ready: rough, tone, ink, lettering.
- Screentone dots, focus lines, speech bubbles with lettering.
- Undo and redo. Save and open the page in the browser.
- Export the page as a flat PNG.
- AI assistant panel: page critique, layout ideas, tone and lettering tips. It can also edit the page: add panels, tone layer, focus lines and bubbles.

## Run it

```bash
npm install
npm run dev
```

Open http://localhost:3000.

## Build

```bash
npm run build
npm start
```

## Keyboard

- `B` brush, `I` ink, `P` pencil, `E` eraser, `T` tone, `F` fill
- `L` line, `R` frame, `O` circle, `A` bubble, `S` focus lines, `H` hand
- Space + drag to pan, Ctrl/⌘ + wheel to zoom
- Ctrl/⌘ + Z undo, Ctrl/⌘ + Shift + Z redo, Ctrl/⌘ + S save
