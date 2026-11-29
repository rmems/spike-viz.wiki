# Export Contract and Fixtures

Source of truth in the repo: [`docs/axon-encoder-export.md`](https://github.com/rmems/spike-viz/blob/main/docs/axon-encoder-export.md)
and [`docs/schema.md`](https://github.com/rmems/spike-viz/blob/main/docs/schema.md);
enforced by `src/spike_viz/export.py` and `src/spike_viz/io.py`.

## Case layout

```text
fixtures/axon-encoder/<encoder>/<case>/
  spikes.npz      # required: t (int64), neuron_id (int64), optional amp (float32)
  meta.json       # required
  stimulus.npy    # optional continuous stimulus
```

Arrays load with `allow_pickle=False`. Missing `spikes.npz` or `meta.json`
raises `SpikeIOError` rather than returning empty spikes.

## `meta.json`

| Key | Required | Rule |
|-----|----------|------|
| `schema_version` | yes | Only `"1.0"` is supported |
| `encoder` | yes | Non-empty string (`rate`, `poisson`, …) |
| `dt_seconds` | yes | Finite, > 0 |
| `seed` | yes | Integer >= 0 |
| `n_neurons` / `n_steps` | yes | >= 1 even when there are no spikes |
| `axon_encoder_git_sha` | no | Full commit when known, else null |
| `synthetic` | no | `true` when not produced by axon-encoder |
| `stimulus_notes`, `notes` | no | Free text |

Composite figures read extra keys (`encoder_config`, `axon_encoder_version`,
`encoding_gains`, `modulators`, exporter patch SHA-256,
`preferred_angles_radians`); see [Figures](Figures).

For dimensionless encoders (latency, population, temporal, predictive),
`dt_seconds` is the exporter's "seconds per displayed step" convention, not a
physical timebase owned by the encoder.

## Generating fixtures

1. axon-encoder's `examples/export_spike_viz.rs` writes staging files
   (`t.npy`, `neuron_id.npy`, `amp.npy`, `stimulus.npy`, `meta.json`).
2. `scripts/pack_axon_export.py` packs staging into `spikes.npz` and
   validates the result through `load_axon_export`.
3. `scripts/generate_fixtures.sh` (`AXON_ENCODER_DIR=...`, optional
   `AXON_ENCODER_GIT_SHA` pin) regenerates the six `shared_sine_v1` cases from a
   clean axon-encoder checkout.
4. `scripts/generate_gain_fixtures.sh` + `scripts/axon_gain_export.patch`
   regenerate the three rate gain cases.
5. `scripts/make_tiny_synthetic_fixture.py` builds the synthetic smoke case.
6. `scripts/make_tiny_fractional_amp_fixture.py` builds `rate/tiny_fractional_amp` ([#56](https://github.com/rmems/spike-viz/pull/56)).

The contract is language-neutral: the Python reference and the Rust core ([Rust-Core](Rust-Core)) both load it, and the parity gate renders the same rate fixtures through both.

## Checked-in fixtures (at `7a99053`)

| Case | Events | `amp` values | Notes |
|------|-------:|---------------|-------|
| `rate/tiny_synthetic` | 7 | 0.5, 1.0 | `synthetic: true`, 8 steps × 4 neurons, no stimulus |
| `rate/tiny_fractional_amp` | 4 | 0.1, 0.7, 0.0, 1.0 (float32) | `synthetic: true`, 4 steps × 2 neurons; added in [#56](https://github.com/rmems/spike-viz/pull/56) to lock the exact f64 widening of fractional amplitudes and the zero-amplitude substitution in the Rust/Python parity report |
| `rate/shared_sine_v1` | 127 | 1.0 | axon-encoder 0.6.0 @ `908a347`, 64 × 8, seed 1592590337 |
| `poisson/shared_sine_v1` | 96 | 1.0 | same stimulus |
| `latency/shared_sine_v1` | 512 | 1.0 | |
| `population/shared_sine_v1` | 567 | 1.0 | scalar Gaussian tuning; no `preferred_angles_radians` |
| `temporal/shared_sine_v1` | 374 | 1.0 | |
| `predictive/shared_sine_v1` | 438 | **−1.0, 1.0** | signed polarity present |
| `rate/shared_sine_gain_0_v1` | 0 | – | firing-rate gain 0 (silence) |
| `rate/shared_sine_gain_1_v1` | 127 | 1.0 | identity gain |
| `rate/shared_sine_gain_2_v1` | 257 | 1.0 | gain 2 |

> **Polarity note.** `docs/schema.md` maps axon-encoder `polarity` to
> `amp = 1.0 / -1.0`, and the predictive fixture does carry `-1.0`. Two code
> comments disagree with that (`SpikeEvents` docstring: "1.0 / 0.0";
> `bloom.py`: "polarity=False as amp=0.0"). Practical effect today:
> `render_raster` draws the predictive fixture's negative events as black and
> `bloom_raster` refuses it with `ValueError`. Use the composite figures, which
> paint event presence (the encoder gallery also marks all-negative bins magenta),
> or pre-process amplitudes yourself.

---

## Versioned experiment bundles

The Rust core implements experiment bundle schema 1.0. `bundle.json` carries the format/version, provenance, and channel index. A bundle contains only channels listed by its manifest, and readers check required capabilities before decoding. Use the adapter interface when writing a new producer, and test its result against the versioned interchange contract.

[docs/experiment-bundle.md](https://github.com/rmems/spike-viz/blob/39f75a8988e89fe2913fef9550ea0931c3bea659/docs/experiment-bundle.md) | [rust/spike-viz-core/src/bundle/adapter.rs](https://github.com/rmems/spike-viz/blob/39f75a8988e89fe2913fef9550ea0931c3bea659/rust/spike-viz-core/src/bundle/adapter.rs) | [rust/spike-viz-core/tests/experiment_bundle.rs](https://github.com/rmems/spike-viz/blob/39f75a8988e89fe2913fef9550ea0931c3bea659/rust/spike-viz-core/tests/experiment_bundle.rs)
