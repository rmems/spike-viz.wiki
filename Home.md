![spike-viz banner](images/banner.jpg)

# spike-viz wiki

[![DeepWiki](https://deepwiki.com/badge.svg)](https://app.devin.ai/org/your-organization-d33af45a/wiki/rmems/spike-viz?branch=main)

PyTorch + CUDA toolkit for visualizing spiking neural network encodings and
activity. [axon-encoder](https://github.com/Limen-Neural/axon-encoder) owns
encoding **truth**; spike-viz only **paints** (load spike exports → rasters /
PNG). The bridge is export-first (`.npz` / `.npy`). spike-viz never
re-encodes stimuli and never invents spikes when a load fails.

| | |
|--|--|
| **Package** | `spike-viz` `0.1.0a0` (Pre-Alpha) |
| **Python** | `>=3.10` (CI: 3.10 and 3.12) |
| **Runtime deps** | `numpy>=1.24`, `torch>=2.0`, `pillow>=10.1` |
| **License** | Apache-2.0 |
| **Charter** | [docs/CHARTER.md](https://github.com/rmems/spike-viz/blob/main/docs/CHARTER.md) |

## Pages

| Page | What it covers |
|------|----------------|
| [Getting-Started](Getting-Started) | Install, verify, fixture → raster PNG |
| [Architecture](Architecture) | Modules and the load → paint flow |
| [API-Reference](API-Reference) | Every public function and class in `spike_viz` |
| [Export-Contract-and-Fixtures](Export-Contract-and-Fixtures) | axon-encoder export layout, `meta.json`, checked-in fixtures |
| [Figures](Figures) | Rate vs Poisson hero, seven-encoder gallery, gain triptych, direction ring, captions |
| [Testing-and-CI](Testing-and-CI) | pytest suite, CUDA skip, GitHub Actions |

## Public API at a glance

```python
from spike_viz import (
    SpikeEvents, SpikeIOError,                 # data model + loud failure
    load_sparse, load_dense, sparse_to_dense,  # spike_viz.io
    AxonExportCase, load_axon_export,          # spike_viz.export
    render_raster, bloom_raster,               # paint a grid
    provenance_caption,                        # caption text from meta.json
    render_rate_poisson_hero,                  # composite figures
    render_encoder_gallery,
    render_gain_triptych,
    render_direction_ring,
)
```

## Product split (from the charter)

| Layer | Owner | Role |
|-------|-------|------|
| Truth | axon-encoder (Rust) | Encode stimuli → spikes |
| Paint | spike-viz (PyTorch, optional CUDA) | Load spike events/arrays → rasters / panels / PNG |
| Bridge | Export contract | Rust writes sparse events; spike-viz only loads and renders |

Non-goals in v0: a second encoder in Python, pyo3 bindings, interactive live UI,
video export, PyPI release automation, porting CUDA.jl kernels.

---

*Refreshed 2026-10-19 by Wiki Keeper (Grok Bot) from code at `main` @ [`7a99053`](https://github.com/rmems/spike-viz/commit/7a990535d5a46a29a690c4350af09e2e674d2dd9) (package `0.1.0a0`).*
