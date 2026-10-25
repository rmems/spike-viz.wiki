# Rust core (`rust/spike-viz-core`, migration in progress)

Landed in [#56](https://github.com/rmems/spike-viz/pull/56) ([`4bebbdf`](https://github.com/rmems/spike-viz/commit/4bebbdf)). spike-viz now has a Cargo workspace at the repo root (`Cargo.toml`, `resolver = "2"`, one member `rust/spike-viz-core`, workspace version `0.1.0`, edition 2021, Apache-2.0). The crate `spike-viz-core` is a reusable library plus a thin `spike-viz` CLI that loads the same export contract (`meta.json` + `spikes.npz`) and paints the same truth-preserving CPU raster as the Python package.

Per [`docs/rust-migration.md`](https://github.com/rmems/spike-viz/blob/main/docs/rust-migration.md) (tracked as Linear RM-1924 / spike-viz issue #30, parent epic RM-1923), the Rust core is the **future primary** implementation. The Python package in `src/spike_viz/` is **not retired**: it stays the operational reference until the parity gates below pass and a later issue flips the primary path. The charter adds milestone `v0.3-rust-core` (in progress).

## Boundaries

- **Truth stays with axon-encoder.** Nothing in the crate encodes spikes.
- **Export-first bridge.** No pyo3 and no in-process binding in either direction; the on-disk files and a JSON report are the only handoff.
- **CPU only.** The Rust build has no CUDA or NVIDIA dependency. CUDA remains an optional Python bloom path.
- **Not published.** `publish = false`; the charter rules out publish automation.
- Dependencies: `npyz` 0.8 (feature `npz`), `png` 0.17, `serde` 1, `serde_json` 1, `thiserror` 2.

## Modules

| File | Role |
|------|------|
| `src/lib.rs` | Public API re-exports and a doctest that renders `rate/tiny_synthetic` (7 events, 8 × 4 raster) |
| `src/events.rs` | `SpikeEvents` (COO sparse `t`, `neuron_id`, optional `amp`) |
| `src/io.rs` | `load_sparse`: `.npz` members and dtype rules |
| `src/meta.rs` | `load_meta`, `ExportMeta`, `REQUIRED_META_KEYS`, `SUPPORTED_SCHEMA_VERSIONS` (schema `"1.0"` only) |
| `src/export.rs` | `load_axon_export` → `AxonExportCase` |
| `src/render.rs` | `sparse_to_dense`, `DenseGrid`, `render_raster`, `render_dense`, `Raster`, `write_png` |
| `src/report.rs` | `semantic_report`, `SemanticReport`, `EventRecord`, `BinRecord` |
| `src/error.rs` | `SpikeIOError` |
| `src/bin/spike-viz.rs` | `spike-viz render` CLI |

## Flow

```mermaid
flowchart LR
    CASE[("fixtures/axon-encoder/&lt;encoder&gt;/&lt;case&gt;/<br/>meta.json + spikes.npz")] --> LAE["load_axon_export()<br/>load_meta() + load_sparse()"]
    LAE --> AEC["AxonExportCase"]
    AEC --> RR["render_raster(events, n_steps, n_neurons, scale)<br/>amp 0 → 1, sparse_to_dense, render_dense"]
    RR --> RAS["Raster (u8 intensities)"]
    RAS --> PNG[["write_png → 8-bit RGB PNG (--out)"]]
    RAS --> REP["SemanticReport::from_render"]
    AEC --> REP
    REP --> JSON[["report JSON (--report)"]]
    JSON --> PAR["tests/test_rust_parity.py<br/>compares with Python reference"]
```

## What is ported

- `load_sparse`: integral floats accepted as indices, unsigned and bool index widening, float / signed-int / bool amplitudes, unsigned amplitudes rejected (mirroring Python), and loud rejection of complex, object, and structured dtypes.
- `load_meta` / `load_axon_export`: required keys, strict types, `schema_version` `"1.0"` only, geometry `>= 1`, finite positive `dt_seconds`, and event-vs-geometry bounds.
- `sparse_to_dense` / `render_raster`: amplitudes accumulate per bin, `amp` defaults to 1.0, events outside the geometry fail loud, zero amplitude becomes unit amplitude at render time only, peak normalization, clip to `[0, 1]`, NumPy-style half-to-even rounding, nearest-neighbour upscaling, black background.
- PNG encode as 8-bit RGB, the same mode as the Python renderer.
- `SemanticReport`: `tool`, `schema_version`, `encoder`, `axon_encoder_git_sha`, `synthetic`, `dt_seconds`, `seed`, `n_steps`, `n_neurons`, `n_events`, `scale`, `width`, `height`, `peak`, the event list, and the non-zero bins with their final `u8` value.

Still Python-only: `load_dense`, bloom / tone-map, the hero, gain triptych, encoder gallery, direction ring, and provenance captions. Each is planned as its own later issue.

## CLI

```text
spike-viz render <CASE_DIR> [--out <PNG>] [--scale <N>] [--report <JSON>]
```

`--scale` is an integer `>= 1` (default 1). At least one of `--out` / `--report` is required, and the two must be different paths. Example from the README:

```bash
mkdir -p out
cargo run --bin spike-viz -- render fixtures/axon-encoder/rate/shared_sine_v1 \
    --out out/rate.png --scale 8 --report out/rate.json
```

## Parity gates

All three must be green before any primary flip. They compare semantic output (events, grid geometry, intensity rules, final `u8` intensities); PNG bytes are not compared, and decoded pixels may differ by ±1 level.

| Gate | Command | Proves |
|------|---------|--------|
| Rust invariants | `cargo test --workspace` | contract loading, raster rules, invalid data fails loud, empty activity, CLI |
| Python regression | `pytest -q` | the reference implementation is unchanged |
| Cross-language parity | `pytest tests/test_rust_parity.py -q` | the CLI renders `rate/tiny_synthetic`, `rate/tiny_fractional_amp`, `rate/shared_sine_v1`, and the silent `rate/shared_sine_gain_0_v1` with the same events, geometry, and intensities as Python |

The parity tests carry a new `rust` pytest marker (declared in `pyproject.toml`) and skip cleanly when `cargo` is unavailable, the same way CUDA tests skip without a GPU.

## Documented divergences

From `docs/rust-migration.md`: seeds are `u64` in Rust (Python accepts larger ints); a `dt_seconds` beyond float range fails in both but Rust reports a JSON parse error; Rust rejects `float16` / `float128` arrays that Python accepts when integral; object arrays fail in both; Rust fails loud on a wrongly typed optional `axon_encoder_git_sha` or `synthetic` (absent and `null` both read as absent) where Python passes it through; Rust expands only a leading `~` / `~/` via `$HOME`; PNG bytes may differ.

---

*Written 2026-10-25 by Wiki Keeper (Grok Bot) from code at `main` @ [`4bebbdf`](https://github.com/rmems/spike-viz/commit/4bebbdf).*
