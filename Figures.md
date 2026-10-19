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

## Seven-encoder gallery

`render_encoder_gallery(case_dirs, *, rate_mode, out_path=None)` — `gallery.py` (added in [#53](https://github.com/rmems/spike-viz/pull/53), `7a99053`)

- One raster per axon-encoder strategy, stacked in this order: Rate, Poisson,
  Latency, Population, Temporal, Predictive, Phase. All seven keys are required;
  `None` paints an outlined **pending** slot with no raster, no spikes and no
  provenance. Phase is pending today because the pinned exporter has no
  PhaseEncoder case.
- Every supplied case must have `synthetic: false`, a full 40-hex
  `axon_encoder_git_sha`, and a finite `stimulus.npy` equal to the shared
  stimulus. Window encoders (latency) must hold each sample for a whole window,
  so their stimulus has to be the shared one repeated row by row. At least one
  non-window export is required to define the sample axis.
- Panels share one width covering every stimulus sample: the width is the LCM of
  every T (at least 512 px) and the height is a multiple of the LCM of every N (at
  least 96 px), so bins are only upsampled by whole factors. An LCM of T above
  2048 or of N above 1024 raises `SpikeIOError`, and so do phase exports with
  `TimeModel::overlapping` slack.
- White means a spike is present (not its amplitude); magenta marks bins where
  every event is negative. Each panel caption gives mode, seed, `dt_seconds`, N,
  T and the full commit; the captions are joined into PNG `Description`. The
  final image is a 2× nearest-neighbour upscale.

```python
from spike_viz import render_encoder_gallery
root = "fixtures/axon-encoder/{}/shared_sine_v1"
render_encoder_gallery(
    {**{e: root.format(e) for e in ("rate", "poisson", "latency",
                                    "population", "temporal", "predictive")},
     "phase": None},
    rate_mode="streaming", out_path="docs/images/encoder-gallery.png")
```

Guide: [docs/encoder-gallery.md](https://github.com/rmems/spike-viz/blob/main/docs/encoder-gallery.md).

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

`render_direction_ring(case, window=None, radius=220, glow=True, out_path=None)` — `direction_ring.py` (added in [`ceae07b`](https://github.com/rmems/spike-viz/commit/ceae07b))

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

*Refreshed 2026-10-19 by Wiki Keeper (Grok Bot) from code at `main` @ [`7a99053`](https://github.com/rmems/spike-viz/commit/7a990535d5a46a29a690c4350af09e2e674d2dd9) (package `0.1.0a0`).*
