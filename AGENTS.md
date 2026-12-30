# AGENTS.md

Static GitHub Pages site for Deterministic Wetware.

## Layout

- `index.html` — landing page (Articles, Games).
- `projects/ai-defender/` — prebuilt game bundle (Vite output with hashed asset names). Don't hand-edit it; refresh it with `make update-ai-defender`. Its thumbnail `ai-defender.png` is copied from `assets/Ship-*.png` by the same target.
- `projects/supply-cart/index.html` — stand-alone three.js model viewer (GLB embedded), copied from `../../Projects-15-10-2026/BlenderWithAI/out/supply_cart/viewer.html`. Don't hand-edit it; refresh it with `make update-supply-cart` (override with `SUPPLY_CART_SOURCE=...`). Its thumbnail `supply-cart.png` is a one-off 256px image cut from the model's `previews_tex/look_hero.png` (grey background keyed out).
- `projects/mech1/index.html` — stand-alone three.js model viewer (GLB with running animation embedded), copied by hand from `../Projects-15-10-2026/BlenderTutorialsAI/projects/mech/mech1/web/index.html`. One local edit: after the Animate toggle is wired up, it calls `document.getElementById("animate").click()` so the animation starts on load; reapply it after re-copying. Its thumbnail `mech1.png` is a one-off 256px render of `final/hero.blend` with the floor hidden and a transparent background.
- `projects/caves/index.html` — stand-alone WebGL 2 cave generator and fly-through, copied unchanged by hand from `../Projects-15-10-2026/KitbashResearch/projects/caves/html/index.html` (built there by `build_html.py`). Don't hand-edit it; re-copy it to update. Its thumbnail `caves.png` is a one-off 256px screenshot of a small 7-room cave seen from above, with the black background keyed out.
- `projects/mech2/index.html` — stand-alone three.js model viewer (GLB with walk animation embedded, starts on load), copied unchanged by hand from `../Projects-15-10-2026/BlenderBlocksToRefined/projects/mech1/html/index.html` (built there by `agents/tools/mech1_viewer.py`; it is `mech1` in that repo, Mech 2 here). Don't hand-edit it; re-copy it to update. Its thumbnail `mech2.png` is a one-off 256px image cut from the left half of that project's `comparison/textured/views.png` (grey background keyed out).
- `style.css` — stylesheet for `index.html`.
- `Makefile` — build tasks. Make is the build tool for this repo.

## Building

Files are served as-is; make only runs maintenance tasks.

Replace `projects/ai-defender/` with `../AIDefenderWeb/deployment` (override with `AI_DEFENDER_SOURCE_DIR=...`):

```sh
make update-ai-defender
```

- `make build` — runs all build steps (`update-ai-defender`, `update-supply-cart`).
- `make run` — builds, then opens `index.html` from disk in Chrome.

## Conventions

- Agent memories live in `agents/memory/` — read `agents/memory/MEMORY.md` at session start and save new memories there.
- Temporary files go in `agents/tmp/` (gitignored).
