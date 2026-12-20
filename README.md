# Thesis 3D Hub — 12 scenes × 7 series, photo → isolated 3D object

Live site: **https://dimonbel.github.io/thesis-3d-hub/**

A central comparison hub for the thesis showcase: the existing multi-view photogrammetry
baseline (COLMAP 4.2.1 + dense stereo + Poisson + isolation + texture) displayed side by side with
every alternative result on the same read-only thesis scenes —
**OpenMVS v2.4.0 (+ develop 663dfe4 texturing)**, **Depth Anything 3 (DA3-SMALL)**,
**TripoSR**, **LingBot-Map (fp16)**, **MapAnything (apache)** and **Apple FLiTo (1-step)**.

This is **v5**: all 12 scene pages show the baseline + **all six solutions** (7 viewer cards each,
**84 cards / 84 mirrored scene GLBs**), the overview matrix is completely filled
(**12 × 7 = 84 cells**), the separate `colab-upgrades.html` page shows the solver Colab Tesla T4
upgrade runs on templeRing (DA3-LARGE-1.1, LingBot-Map 16 frames, MapAnything 8 views), and the
new **`pipeline-colab.html`** page compares **my own thesis pipeline** run on a free Colab Tesla T4
(reconstruct → isolate → export) against the local baselines for templeRing and bust. Existing v3
and v4 content and review fixes are kept.

## Pages

| Page | Content |
|---|---|
| `index.html` | context, honesty banner, v5 "My own thesis pipeline on Colab T4 — tested: local vs Colab" section, solver Colab-upgrades callout, filled 12×7 coverage matrix, 12 scene tiles, solutions at a glance + pipeline panel, headline findings, reproduce links |
| `templeRing.html`, `dinoRing.html`, `templeSparse.html`, `dinoSparse.html`, `bust.html`, `ganesha.html`, `fine_dino_skull.html`, `fine_fence.html`, `fine_flower.html`, `fine_octopus.html`, `fine_plant.html`, `ignatius.html` | baseline + OpenMVS + DA3-SMALL + TripoSR + LingBot-Map + MapAnything + FLiTo side by side, per-scene comparison table, honest notes, scene facts (templeRing and bust also link the pipeline-on-Colab page; templeRing also links colab-upgrades) |
| `pipeline-colab.html` | **v5** — "My thesis pipeline — local vs Colab T4": 7 viewer cards (templeRing: shared baseline, local 200k twin, Colab control, Colab high-VRAM; bust: shared baseline, local web copy, Colab high-VRAM), per-case numbers tables (settings, stage times, peak RSS/VRAM, fused points, faces, full GLB, web GLB), honest verdict and provenance caveats |
| `colab-upgrades.html` | solver Colab T4 upgrade probes on templeRing: baseline + DA3-LARGE-1.1 8v@504 Poisson, 12v@420 Poisson, LingBot-Map 16-frame points, MapAnything 8v@518 — 5 viewer cards, numbers, honest notes; outside the 12×7 grid |
| `findings.html` | what changed in v5/v4, input budgets & measured cost, per-solution findings/limitations table, coverage matrix, pipeline-on-Colab table, solver Colab T4 upgrade table, cross-cutting limits |
| `sources.html` | per-scene baseline provenance (12), standalone sites/repos/upstream links incl. FLiTo, pipeline-on-Colab record (`#src-pipeline`), hub build notes |
| `manifest.json` | schema `thesis-3d-hub-manifest/5`: 84 scene `items` + 4 `colab_upgrades` + 5 `pipeline_colab` (+ `pipeline_colab_reference` and `pipeline_colab_probe`), 38 `not_mirrored` entries, baseline provenance; local paths replaced by logical `showcase/...` / `obj3d-agents/...` identifiers |
| `fine-octopus.html`, `fine-dino-skull.html`, `fine-plant.html` | redirect stubs to the underscore URLs |

## Honesty

No ground-truth 3D geometry exists for these scenes, so no Chamfer distance, F-score, PSNR or
SSIM is reported anywhere. Everything is a visual or structural/proxy observation. Input budgets
differ sharply (baseline 16–66 frames, OpenMVS registered views + masks, DA3 12–16 views, TripoSR
1 frame, FLiTo 1 frame on a Colab T4, LingBot-Map 6 frames, MapAnything 2 views), so comparisons
are qualitative. Full coverage does not mean full quality: partial/poor results are flagged.

**My pipeline on Colab T4 (v5):** only reconstruct → isolate → export ran on the T4 (local masks,
COLMAP sparse cameras and viewset reused; no re-SfM); the Colab code tree (2026-12-16, HEAD
`6f3bbed` + uncommitted changes) is not the 2026-12-03 local commit `cbe3bbe`, so the templeRing
control is a current-code control, not a replay; there is no Colab bust control. Verdict:
templeRing — local slightly cleaner, Colab high-VRAM gives no visible gain over the control
(inert pixel caps at 640×480); bust — mixed (cleaner face/shirt texture but a missing chunk of the
top/back-left hair/skull, also present in the unoptimised Colab GLB). The T4 was not VRAM-bound
(peak 0.25–0.97 GB); cost is time. No accuracy claims.

## Assets and viewer

- **93 GLBs (272,776,592 B)**: 84 scene-card GLBs (12 baseline copies + 72 primary solution results
  — OpenMVS, DA3-SMALL, TripoSR, LingBot-Map, MapAnything and FLiTo on all 12 scenes each),
  4 solver Colab T4 upgrade GLBs under `assets/colab/` (DA3-LARGE-1.1 8-view and 12-view Poisson
  meshes, LingBot-Map 16-frame points, MapAnything 8-view per-view meshes) and 5 pipeline-on-Colab
  web GLBs under `assets/pipeline_colab/` (`local_templeRing.glb` 6,008,056 B, `temple_control.glb`
  6,003,320 B, `temple_highvram.glb` 6,004,304 B, `local_bust.glb` 5,560,104 B,
  `bust_highvram.glb` 7,792,768 B). 92 of 93 are byte-identical to their source files;
  `assets/baseline/fine_plant.glb` adds one glTF node rotation (+28 B) because the shared baseline
  file is stored upside-down relative to Y-up. The shared baseline cards on `colab-upgrades.html`
  and `pipeline-colab.html` reuse `assets/baseline/templeRing.glb` and `assets/baseline/bust.glb`.
- `model-viewer.min.js` is the unmodified Google model-viewer 0.8.2 bundle (955,556 B) copied
  from `showcase/_shared/model-viewer.min.js`. No CDN, no external fonts, relative paths only.
- No raw input photographs, masks, PLYs, depth maps or logs are published here; the standalone
  solution sites hold the extended records. Not mirrored (listed in `manifest.json`):
  DA3-LARGE point-cloud GLBs, LingBot/MapAnything PLYs, FLiTo 3DGS splat PLYs and raw Colab GLBs,
  the 2 shared-baseline duplicates and the 3 full unoptimised Colab pipeline `object.glb` files.

## Rebuild / provenance

Generated by `../build/build_hub.py` (Python 3.12, stdlib only) from the worker projects'
`results.json` / `README.md`, `showcase/_shared/baseline/baseline.json` and (v5)
`showcase/obj3d_pipeline_colab/processed/summary.json` + `web/web_manifest.json`. It is not needed
to view the site. Site total is 274.67 MB (118 files); published in December 2026.
