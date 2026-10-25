# Getting Started

## Install

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -e ".[dev]"
```

**CUDA is optional.** spike-viz imports and runs every loader and renderer on
CPU. `bloom_raster(device="cuda")` falls back to CPU with a warning when no GPU
is available. Install a CPU-only or CUDA build of PyTorch for your machine.

Verify:

```bash
python -c "import spike_viz; print(spike_viz.__version__)"   # 0.1.0a0
pytest -q
```

## Rust core (optional)

With a Rust toolchain, from the repo root:

```bash
cargo test
mkdir -p out
cargo run --bin spike-viz -- render fixtures/axon-encoder/rate/shared_sine_v1 \
    --out out/rate.png --scale 8 --report out/rate.json
```

See [Rust-Core](Rust-Core).

## Fixture → raster PNG

From the repository root (mirrors the README quickstart):

```python
from pathlib import Path
from spike_viz import load_axon_export, render_raster

case = load_axon_export("fixtures/axon-encoder/rate/tiny_synthetic")
print(case.meta["encoder"], len(case.events))

Path("out").mkdir(exist_ok=True)
render_raster(
    case.events,
    n_steps=case.meta["n_steps"],
    n_neurons=case.meta["n_neurons"],
    scale=16,                 # the tiny fixture is 8 x 4 pixels
    out_path="out/raster.png",
)
```

`tiny_synthetic` is a small, schema-valid **synthetic** fixture (`synthetic`
is true in its meta). The `shared_sine_v1` cases are real axon-encoder exports;
see [Export-Contract-and-Fixtures](Export-Contract-and-Fixtures).

## Neon bloom

```python
from spike_viz import bloom_raster
rgb = bloom_raster(case.events, n_steps=case.meta["n_steps"],
                   n_neurons=case.meta["n_neurons"], sigma=2.0,
                   colormap="inferno", device="cpu", out_path="out/bloom.png")
```

Returns a `uint8` RGB array of shape `(N, T, 3)`.

## Next steps

- [API-Reference](API-Reference) for every parameter.
- [Figures](Figures) for the captioned, provenance-pinned stills.

---

*Refreshed 2026-10-19 by Wiki Keeper (Grok Bot) from code at `main` @ [`7a99053`](https://github.com/rmems/spike-viz/commit/7a990535d5a46a29a690c4350af09e2e674d2dd9) (package `0.1.0a0`).*
