# Changelog

## 0.5.0

- `add_tracks` simplifies each track by default (`simplify=1.0`, in mm):
  Ramer-Douglas-Peucker drops the steps that lie within 1 mm of the line
  through the steps kept, so long tracks of many short Geant4 steps are drawn
  from a few points. A 140 MeV muon event's scene goes from 5.8 MB to 14 kB
  (48,007 steps to 103 points, with `max_spacing` below). `simplify=None` draws every step, as before.
- Hover over a simplified track: each kept point shows the summed energy of the
  steps since the previous kept point, with " (N steps)" when it stands for
  more than one. Layer labels still give the total energy of all steps.
- `add_tracks(max_spacing=50.0)` (mm) also keeps a point every 50 mm of path
  length on simplified tracks, so long straight stretches still have points to
  hover over; `max_spacing=None` keeps only the points the simplification needs.

## 0.4.0

**Breaking:** the per-step track column `deposited_energy` is now `energy`.

- Tracks and deposits use quenched energy by default: `load_event` reads
  `trackQDep` (`quenched=False` reads `trackDep`), and `add_tracks` and
  `add_deposits` label it as quenched (`quenched=False` for raw deposits).
- `add_tracks(min_energy=...)` keeps only tracks whose summed energy is above
  the cut.
- `particle` is now a required dependency, so layers are named `e-`, `gamma`
  etc. rather than `PDG 11`. The `particle` extra is gone.
- The volume threshold slider now runs to 1 (was 0.6).

## 0.3.1

- Fix: views were blurry on pages that scale their content, such as reveal.js
  slides on a screen bigger than the deck size. The canvas now draws at the
  size the view takes on screen (up to 3 canvas pixels per CSS pixel), and
  follows the page when it rescales on a window resize.

## 0.2.2

- The title and controls (sliders, checkboxes, reset view) now start hidden
  behind an "options" button in the top-left corner, so they don't cover the
  view on small screens. Click it to show or hide them. In a `DisplayMenu`
  they stay open or closed when you pick another display.

## 0.2.1

- Fix: displays drew nothing ("THREE is not defined") on pages with an AMD
  loader such as require.js, which Quarto and Jupyter load. three.js now loads
  with the loader's `define` hidden, so it always sets `window.THREE`.

## 0.2.0

A rewrite on three.js. **Breaking:** the Plotly functions are gone.

- New `EventDisplay` API (`add_volume`, `add_deposits`, `add_tracks`,
  `add_vertices`, `add_line`, `add_points`, `to_html`, `write_html`). Replaces
  `plot_tracks`, `plot_truth_vertices`, `plot_voxels` and the Plotly figures.
- Voxel images are ray-marched on the GPU (sharp cubes, smooth, or
  maximum-intensity projection) with shared threshold/density/gamma sliders.
- Axes with mm tick labels, per-layer toggles, hover read-outs, colour bars.
- Pages embed in Jupyter, Quarto and claude.ai artifacts; `lib="inline"`
  makes a page that works offline.
- `DisplayMenu` pages through several displays (e.g. events) in one view, and
  `EventDisplay(bounds=...)` fixes the view box.
- Plotly dependency removed.
- CI: ruff, pytest and a headless-browser smoke test.

## 0.1.0

Plotly event display.
