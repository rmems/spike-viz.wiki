# Getting Started

## Install

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -e ".[dev]"
```

**CUDA is optional.** spike-viz must import and run loaders on CPU without a
GPU; GPU paths (bloom, dense acceleration) are additive — never required for
install. Install a CPU-only or CUDA build of PyTorch for your machine.

Verify:

```bash
python -c "import spike_viz; print(spike_viz.__version__)"
pytest -q
```

## Load your first export

```python
from spike_viz import load_axon_export

case = load_axon_export("fixtures/axon-encoder/rate/tiny_synthetic")
print(case.meta["encoder"], len(case.events))
```

`load_axon_export` reads an axon-encoder export directory (sparse spike events
in `.npz` / `.npy` plus `meta.json`) into an `AxonExportCase`. The bundled
`fixtures/axon-encoder/rate/tiny_synthetic` case is a small deterministic
synthetic smoke-test fixture — not real axon-encoder output.

## Render a raster

```python
from spike_viz import load_axon_export, render_raster

case = load_axon_export("fixtures/axon-encoder/rate/tiny_synthetic")
img = render_raster(case.events, n_steps=8, n_neurons=4, out_path="raster.png", scale=8)
```

`render_raster` draws a dark-theme grayscale raster (time horizontal, neurons
vertical) and returns a PIL image; `out_path` saves a PNG. `n_steps` /
`n_neurons` are required when passing sparse `SpikeEvents`; the brightest bin
maps to full white. Other loaders: `load_sparse`, `load_dense`,
`sparse_to_dense` (see `spike_viz.io`).

## Next steps

- Export format details: `docs/schema.md` and `docs/axon-encoder-export.md`
  in the repo.
- Roadmap and milestones: [GitHub
  issues](https://github.com/rmems/spike-viz/issues).
