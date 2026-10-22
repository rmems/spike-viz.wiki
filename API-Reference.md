# API Reference

Everything below is exported from `spike_viz/__init__.py` (`__all__`).

## Data model and loaders

### `SpikeEvents` (`events.py`)
COO-like sparse spikes: parallel arrays of equal length.

| Field | dtype | Meaning |
|-------|-------|---------|
| `t` | int64 | Step index (encoder step, not seconds) |
| `neuron_id` | int64 | Neuron / channel index (axon-encoder `channel`) |
| `amp` | float32 or `None` | Optional amplitude; `None` means presence = 1.0 |

### `SpikeIOError` (`io.py`)
Raised for missing or invalid spike data. Message is explicit; spikes are never invented.

### `load_sparse(path) -> SpikeEvents`
Reads a `.npz` with required arrays `t`, `neuron_id` and optional `amp`.

### `load_dense(path) -> ndarray`
Reads a dense `[T, N]` grid from `.npy` or `.npz` (array named `dense`, or the
sole array). Floating, boolean and integer dtypes are allowed; complex, unicode
and object arrays are rejected.

### `sparse_to_dense(events, n_steps, n_neurons, *, accumulate=True) -> float32 [T, N]`
`accumulate=True` sums amplitudes per bin; `False` is last-write-wins in event order.

### `load_axon_export(case_dir) -> AxonExportCase` (`export.py`)
Loads `<case>/spikes.npz` + `<case>/meta.json` (+ optional `stimulus.npy`).
`AxonExportCase` fields: `path`, `events`, `meta`, `spikes_path`,
`meta_path`, `stimulus_path` (`Path | None`; the array is not loaded here).
Required meta keys: `encoder`, `dt_seconds`, `seed`, `n_neurons`,
`n_steps`, `schema_version`; supported `schema_version`: `"1.0"`.
(`load_meta` lives in `export.py` but is not part of `__all__`.)

## Renderers

### `render_raster(data, *, n_steps=None, n_neurons=None, out_path=None, scale=1) -> PIL.Image`
Dark-theme grayscale raster. `data` is `SpikeEvents` (needs `n_steps` and
`n_neurons`) or a dense `[T, N]` array. Brightest bin maps to full white.
Image size is `T*scale` × `N*scale` (nearest-neighbor upscale). `out_path` saves a PNG.

### `bloom_raster(grid, *, n_steps=None, n_neurons=None, sigma=2.0, intensity=1.0, gamma=2.2, colormap="inferno", device="cpu", out_path=None) -> uint8 (N, T, 3)`
Pipeline (same on CPU and CUDA): transpose to `[N, T]` → separable Gaussian blur
→ peak-normalize → `log1p` tone-map → gamma → colormap LUT → `uint8` RGB.
- `sigma=0` disables blur.
- `colormap`: `inferno` (default), `magma`, `plasma`, `viridis`, `hot`,
  `grayscale`/`gray`/`grey`; or a `(M, 3|4)` LUT array; or a callable.
- `device`: `"cpu"` or `"cuda"`; CUDA without a GPU falls back to CPU with a warning.
- Negative cells raise `ValueError`.

### `provenance_caption(meta_path, *, out_path=None) -> str`
Deterministic one-line caption in fixed order: encoder, dt_seconds, seed, N, T,
axon_encoder_git_sha (full, or `unknown`), plus `synthetic=true` for synthetic
exports. `out_path` writes a UTF-8 sidecar with one trailing newline, always `LF` even on Windows (`newline="\n"`, [#58](https://github.com/rmems/spike-viz/pull/58)); the parent
directory must already exist, and writing over the metadata file itself (including
via symlink/hard link) raises `SpikeIOError`.

### `render_rate_poisson_hero(rate_case_dir, poisson_case_dir, *, rate_mode, out_path=None) -> PIL.Image`
See [Figures](Figures#rate-vs-poisson-hero). `rate_mode` is `"streaming"` or `"batch"` and is required.

### `render_encoder_gallery(case_dirs, *, rate_mode, out_path=None) -> PIL.Image` (`gallery.py`)
See [Figures](Figures#seven-encoder-gallery). `case_dirs` must map exactly the seven
keys `rate`, `poisson`, `latency`, `population`, `temporal`, `predictive`, `phase`
to a case directory or `None` (an explicit "pending" slot); missing or extra keys raise
`ValueError`. `rate_mode` is `"streaming"` or `"batch"` and is required.

### `render_gain_triptych(silence, normal, elevated, out_path=None, scale=2) -> PIL.Image`
See [Figures](Figures#rate-gain-triptych). Takes three `AxonExportCase` objects.

### `render_direction_ring(case, window=None, radius=220, glow=True, out_path=None) -> PIL.Image`
See [Figures](Figures#preferred-direction-ring).

---

*Refreshed 2026-10-21 by Wiki Keeper (Grok Bot) from code at `main` @ [`5a0eaf0`](https://github.com/rmems/spike-viz/commit/5a0eaf0fe3d773c35575551200f2a750f2a7fefb) (package `0.1.0a0`).*
