# Figures

The composite renderers are CPU-only (Pillow built-in fonts, no matplotlib) and
refuse anything they cannot verify. Each one draws a visible provenance caption
and embeds the same text in the PNG.

## Rate vs Poisson hero

`render_rate_poisson_hero(rate_case_dir, poisson_case_dir, *, rate_mode, out_path=None)` — `hero.py`

- Both cases must be real exports (`synthetic: false`) with full axon-encoder
  commit SHAs, identical finite `[T, N]` `stimulus.npy` arrays, and equal N, T
  and `dt_seconds`; otherwise `SpikeIOError`.
- `rate_mode` (`"streaming"` | `"batch"`) is required because the export schema
  does not record it. The checked-in `rate/shared_sine_v1` is streaming.
- Paints **event presence** on shared time/neuron scales; the 64-step, 8-neuron
  fixtures give a 2048 × 720 image. Larger grids grow the canvas instead of
  downsampling events away. Text lands in `image.info["Description"]`.

```python
from spike_viz import render_rate_poisson_hero
render_rate_poisson_hero("fixtures/axon-encoder/rate/shared_sine_v1",
                         "fixtures/axon-encoder/poisson/shared_sine_v1",
                         rate_mode="streaming", out_path="docs/images/rate-vs-poisson.png")
```

Guide: [docs/rate-vs-poisson-hero.md](https://github.com/rmems/spike-viz/blob/main/docs/rate-vs-poisson-hero.md).

## Rate gain triptych

`render_gain_triptych(silence, normal, elevated, out_path=None, scale=2)` — `gain_triptych.py`

- Three `AxonExportCase`s that share encoder config, dt, seed, N, T, a full
  upstream commit and the exporter patch SHA-256, with identical `stimulus.npy`
  and identical `modulators` (null for direct gains).
- `encoding_gains` must be numeric and identity except `firing_rate_scale`
  = 0, 1, and > 1 respectively. Violations raise `ValueError`.
- Cyan bins show event presence. No gain scaling, resampling, jitter or bloom is
  applied in Python. Captions go into PNG `Description`.

Checked-in cases: `rate/shared_sine_gain_{0,1,2}_v1` (0 / 127 / 257 events).
Guide: [docs/gain-triptych.md](https://github.com/rmems/spike-viz/blob/main/docs/gain-triptych.md).

## Preferred-direction ring

`render_direction_ring(case, window=None, radius=220, glow=True, out_path=None)` — `direction_ring.py` (added in `847d833`)

- Requires `case.meta["preferred_angles_radians"]`: N finite angles indexed by
  neuron id, zero = east, counterclockwise positive. Geometry is never inferred
  from neuron order or scalar tuning centers.
- `window` is a half-open integer step interval `[start, stop)`; `None` means
  the last step `[T-1, T)`. Every event counts once regardless of amplitude
  sign; brightness and dot size scale by the window's max count. Muted dots are
  inactive neurons.
- `radius` must be an integer >= 32; plots larger than 4096 px are rejected.
- Provenance (encoder, dt, seed, N, T, commit or `unknown`, synthetic status,
  window) is drawn and stored in the PNG `provenance` text field.
- **Fixture still pending:** the checked-in `population/shared_sine_v1` export has
  scalar Gaussian tuning and no preferred angles, so it is rejected (issue #17).

## Captions on their own

`provenance_caption(meta_path, *, out_path=None)` returns the one-line caption
used for figures. See [API-Reference](API-Reference).

---

*Refreshed 2026-10-14 by Wiki Keeper (Grok Bot) from code at `main` @ [`847d833`](https://github.com/rmems/spike-viz/commit/847d8337784cca66ec2fa6fe9f17fdc3880a42aa) (package `0.1.0a0`).*
