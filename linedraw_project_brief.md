# Linedraw Studio — Project Brief for Claude Code

## What We're Building

A self-contained local web app (single HTML file + supporting JS files) that serves as a proper UI for a custom pet portrait / line art pipeline. The goal is to replace a fragile, stateless HTML prototype with a polished tool that supports iterative creative work — with parameter memory, run history, and SVG export.

---

## Background

The user has built a custom art pipeline that converts photos into hatched line drawings (SVGs) using a JavaScript port of the `linedraw` algorithm. The output aesthetic is a distinctive two-tone hatched style — dark lines on colored paper — that has strong potential as a product (custom pet portraits, people portraits, band art, tattoo reference, etc.), sold as physical 8x10 prints.

The current setup is unstable (freezes occasionally) and has no way to save or recall parameters between runs, which kills creative flow. The fix is a proper local UI.

---

## Current Tech Stack

- **Mac** (local development)
- **No framework / no server** — currently runs as a plain HTML file opened directly in the browser
- **linedraw.js** — the core algorithm, runs as a Web Worker (`importScripts('helpers.js')`)
- **helpers.js** — dependency of linedraw.js (contains `defaultControls`, `pixelProcessor`, `sortlines`, `perlinNoise`, `postLines`)
- The existing HTML file loads the worker and renders output to a canvas/SVG

---

## linedraw.js Parameters

These are all the exposed controls (from the `postMessage(['sliders', ...])` call at the top of linedraw.js):

| Parameter | Type | Default | Range |
|---|---|---|---|
| Contours | checkbox | true | — |
| Contour detail | slider | 8 | 1–16 |
| Hatching | checkbox | true | — |
| Hatch scale | slider | 8 | 1–24 |
| Light threshold | slider | 144 | 0–255 |
| Mid threshold | slider | 64 | 0–255 |
| Dark threshold | slider | 16 | 0–255 |
| Crosshatch | checkbox | false | — |
| Noise scale | slider | 1 | 0–2 (step 0.1) |
| Noise frequency | slider | 1 | 0.1–5 (step 0.1) |
| Optimize route | checkbox | true | — |

---

## What to Build

### Core Requirements

1. **Photo drop zone** — drag-and-drop or click-to-upload a photo (JPEG/PNG), preview it before processing

2. **Parameter panel** — all sliders and checkboxes listed above, with their correct defaults, visible and adjustable at all times

3. **Run button** — triggers the linedraw Web Worker with current parameters; shows a status/progress message while running (the worker posts `['msg', "..."]` messages during processing)

4. **Live output preview** — renders the SVG output on-screen after each run

5. **Parameter memory** — when a run completes, save the full parameter set used to `localStorage` so it persists across page reloads. On load, restore the last-used parameters into the sliders.

6. **Run history / sidecar JSON** — maintain a log of past runs (timestamp + parameters used + maybe a thumbnail). User should be able to click a past run and restore its parameters.

7. **SVG export** — download the output SVG file with a meaningful filename (e.g. `portrait_20260317_hatch8_light144.svg`)

8. **JSON export** — alongside or bundled with SVG export, save a `.json` file of the parameters used to generate it (so the user can always recreate or resume from any output)

9. **Background color picker** — the output SVGs are printed on colored paper; it would be useful to preview different background colors in the app (this is a display-only feature, not baked into the SVG)

### Nice-to-Have

- **Side-by-side view** — original photo on left, line drawing output on right
- **Zoom/pan** on the output SVG (it can be detailed)
- **Preset slots** — save 3–5 named parameter presets (e.g. "Dense cat", "Loose dog") that can be loaded instantly
- **Re-run last** button — re-runs with identical parameters (useful for checking if output is deterministic)

---

## File Structure (Expected)

```
/linedraw-studio/
  index.html          ← the app (self-contained)
  linedraw.js         ← existing worker file (do not modify core algorithm)
  helpers.js          ← existing dependency (do not modify)
```

All UI, state management, and localStorage logic lives in `index.html` (or a companion `app.js` if it gets large).

---

## How the Worker Communication Works

The worker (`linedraw.js`) expects to receive `[config, pixData]` and posts back messages:

**Incoming (from worker):**
- `['sliders', [...]]` — sent on init, provides the slider definitions
- `['msg', "string"]` — status updates during processing
- `['lines', [...]]` — final output (array of polylines as coordinate arrays)

**Outgoing (to worker):**
- `[config, pixData]` — config is an object with all parameter values + `width` and `height`; pixData is the raw pixel array from a canvas

The existing HTML file has working worker communication — reference it when wiring up the new UI.

---

## Design Direction

- Clean, dark-mode UI feels right for an art tool
- The output aesthetic is graphic/editorial — the UI should feel intentional, not generic
- Sliders should feel precise (show numeric value, allow direct numeric input if possible)
- This is a single-user local tool, not a web app — performance and reliability over polish

---

## What's NOT in Scope

- Any server-side component
- Inkscape integration (user handles post-processing in Inkscape separately — simplify paths, light line edits)
- Multi-user or cloud features
- Etsy/print-on-demand integration (future phase)

---

## Context on End Product

The user is developing this as the backbone of a custom portrait business — 8x10 physical prints, ~$80/piece, potentially framed. The style is distinctive enough to build a brand around. The pipeline is: photo upload → this app → SVG → Inkscape (path simplify + minor edits) → Cricut Maker 4 (cut/draw) → physical print. Automation and reliability of this tool directly affects how many orders can be processed.
