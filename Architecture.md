# Architecture

spike-viz is a small, flat package under `src/spike_viz/`. Since [#56](https://github.com/rmems/spike-viz/pull/56) a Rust-first core in `rust/spike-viz-core` ports the load and raster path (see [Rust-Core](Rust-Core)); the Python package below remains the operational reference until the parity gates pass. Every figure starts
from files on disk written by axon-encoder; nothing in this package encodes a
stimulus.

## Modules

| Module | Role |
|--------|------|
| `events.py` | `SpikeEvents`: COO-style parallel arrays `t`, `neuron_id`, optional `amp` |
| `io.py` | `load_sparse` (`.npz`), `load_dense` (`.npy` / `.npz`), `sparse_to_dense`, `SpikeIOError` |
| `export.py` | `load_meta`, `load_axon_export` → `AxonExportCase` (spikes + validated `meta.json` + optional `stimulus.npy` path) |
| `render.py` | `render_raster`: CPU dark-theme grayscale raster |
| `bloom.py` | `bloom_raster`: Gaussian bloom + tone-map + colormap, CPU or CUDA via PyTorch |
| `caption.py` | `provenance_caption`: deterministic one-line caption (+ optional sidecar) |
| `hero.py` | `render_rate_poisson_hero`: Rate vs Poisson composite still |
| `gallery.py` | `render_encoder_gallery`: seven axon-encoder strategies stacked on one shared stimulus-sample axis |
| `gain_triptych.py`, `gain_captions.py` | `render_gain_triptych`: silence / normal / elevated gain panels |
| `direction_ring.py` | `render_direction_ring`: preferred-direction still from explicit export geometry |

## Data flow

```mermaid
flowchart LR
    AE["axon-encoder<br/>examples/export_spike_viz.rs"] -->|t.npy, neuron_id.npy,<br/>amp.npy, stimulus.npy, meta.json| PACK["scripts/pack_axon_export.py"]
    PACK -->|spikes.npz + meta.json<br/>+ stimulus.npy| CASE[("fixtures/axon-encoder/&lt;encoder&gt;/&lt;case&gt;/")]
    CASE --> LAE["load_axon_export()"]
    LAE --> AEC["AxonExportCase<br/>events · meta · stimulus_path"]
    NPZ[(".npz / .npy")] --> LS["load_sparse() / load_dense()"]
    LS --> SE["SpikeEvents or dense [T, N]"]
    AEC --> SE
    SE --> S2D["sparse_to_dense()"]
    S2D --> RR["render_raster()<br/>grayscale PIL image"]
    S2D --> BR["bloom_raster()<br/>uint8 RGB (N, T, 3)"]
    AEC --> HERO["render_rate_poisson_hero()"]
    AEC --> GAL["render_encoder_gallery()"]
    AEC --> TRI["render_gain_triptych()"]
    AEC --> RING["render_direction_ring()"]
    AEC -. meta_path .-> CAP["provenance_caption()"]
    HERO --> PNG[["PNG + embedded text metadata"]]
    GAL --> PNG
    TRI --> PNG
    RING --> PNG
    RR --> PNG2[["PNG (pixels only)"]]
    BR --> PNG2
```

## Conventions that hold across renderers

- **Axes:** time is horizontal (columns), neuron is vertical (rows). A `[T, N]`
  grid is transposed to an `[N, T]` image.
- **Fail loud:** missing or malformed files raise `SpikeIOError`; invalid
  comparisons in the composite figures raise `SpikeIOError` or `ValueError`.
  No synthetic spikes are substituted.
- **Zero amplitude stays visible:** `render_raster` and `bloom_raster` both
  rewrite `amp == 0` to `1.0` before densifying, so a recorded event never
  disappears into the background.
- **Negative amplitude is not drawn as a second polarity:** `render_raster`
  peak-normalizes and clips to `[0, 1]`, so negative bins render black;
  `bloom_raster` raises `ValueError("grid must be non-negative")`. The hero,
  triptych and ring paint **event presence**, so they are unaffected by sign. The
  encoder gallery also paints presence, but colours a bin magenta when every event
  in it has negative amplitude (`gallery.py` `_raster_pixels`).
- **Provenance:** `render_raster` / `bloom_raster` save pixels only. The hero,
  gallery, triptych and ring draw visible captions and also embed them as PNG text
  (`Description` for hero/gallery/triptych, `provenance` for the ring).
- **CPU always works.** Only `bloom_raster` has a CUDA path; requesting CUDA on a
  machine without a GPU warns and uses CPU. The Rust core has no CUDA path at all.

---

*Refreshed 2026-10-25 by Wiki Keeper (Grok Bot) from code at `main` @ [`4bebbdf`](https://github.com/rmems/spike-viz/commit/4bebbdf) (package `0.1.0a0`).*
