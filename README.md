# Rafi Rig — Dui Kotha Basic Rig

A basic, proper skeleton rig for Rafi, built in code — not a pose slideshow.

**Live demo:** https://nekolovee.github.io/rafi-rig/

## What it is

- One SVG character, split into layers with real pivots:
  neck → head, shoulder → elbow → wrist → hand
- Every parameter eases toward its target every frame at 60fps
  (`current += (target-current) × (1-e^(-dt×speed))`), so motion is
  continuous — no hard cuts, no pose swaps.
- Mouth shapes cross-fade over ~90ms, never hard-swap.
- Joints are hidden by overlap + a cuff disc at wrist/elbow, so there
  is no sharp cut or gap when a limb rotates.
- Hands are solid mitten-style shapes, no detailed fingers, rotating
  at the wrist — as requested.

## Controls

- **Play demo line** — wave hello, then talk the Bengali line with head nods.
- **Wave / Talk / Idle** — live rig actions.
- Sliders: head turn, head tilt, brows, mouth (closed / ee_small /
  ah_open / oo_round), arm raise, wave.

## How to adapt it

Add a bone by adding a `<g>` with a pivot and one entry in `RIG`
in the script. The same pattern scales to Tania, Dopa, or a full body.
This is the pattern to port into `character-lab/src/stage-renderer.js`.

## Files

- `index.html` — the whole rig, single file, no build step, no dependencies.
