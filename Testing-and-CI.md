# Testing and CI

## Running tests

```bash
pytest -q          # CPU; CUDA-marked tests auto-skip without a GPU
pytest -q -rs      # what CI runs (shows skip reasons)
```

`tests/conftest.py` skips every test marked `@pytest.mark.cuda` when
`torch.cuda.is_available()` is false (or torch fails to import). The `cuda`
marker is declared in `pyproject.toml`, as is the `rust` marker ([#56](https://github.com/rmems/spike-viz/pull/56)) for tests that need the Rust toolchain; those skip when `cargo` is unavailable.

```bash
cargo test --workspace               # Rust core (CPU only)
pytest tests/test_rust_parity.py -q  # Rust/Python semantic parity gate
```

## Suite (test functions per file at `5a0eaf0`)

| File | Tests | Covers |
|------|------:|--------|
| `test_import.py` | 1 | package import / version |
| `test_io.py` | 15 | `load_sparse`, `load_dense`, `sparse_to_dense` |
| `test_export.py` | 14 | `load_axon_export`, meta validation, fixtures |
| `test_render.py` | 11 | `render_raster` (incl. zero-amp events stay visible) |
| `test_bloom.py` | 16 | `bloom_raster` CPU path, plus CPU/CUDA parity (skipped without GPU) |
| `test_cuda.py` | 1 | CUDA bloom path (skipped without GPU) |
| `test_caption.py` | 13 | `provenance_caption` and sidecars (the symlink case skips on Windows when symlink creation lacks privilege, WinError 1314) |
| `test_hero.py` | 21 | Rate vs Poisson hero + triptych |
| `test_direction_ring.py` | 13 | `render_direction_ring` |
| `test_gallery.py` | 10 | `render_encoder_gallery` (some parametrized) |
| `test_rust_parity.py` | 2 | Rust CLI vs Python on four rate fixtures (parametrized) and the silent gain-0 export ([#56](https://github.com/rmems/spike-viz/pull/56); marker `rust`) |

Rust tests in `rust/spike-viz-core/tests/` ([#56](https://github.com/rmems/spike-viz/pull/56)): `export_contract.rs` 33, `load_sparse.rs` 25, `render_raster.rs` 20, `cli.rs` 12, `semantic_report.rs` 7, plus 15 unit tests in `src/` and the `lib.rs` doctest. See [Rust-Core](Rust-Core#parity-gates).

## CPU/CUDA bloom parity ([#57](https://github.com/rmems/spike-viz/pull/57), `b1c1521`)

Four `@pytest.mark.cuda` tests in `test_bloom.py` (nine cases once the six
parameter sets are expanded) compare the CUDA bloom path with the CPU path on a
shared deterministic `[24, 12]` grid and on the golden `rate/tiny_synthetic`
fixture:

- the tone-mapped heat frame before the colormap lookup, across six parameter
  sets, with `torch.testing.assert_close` at `atol=1e-4`, `rtol=1e-3` (float32
  convolution sums in a different order on cuDNN/cuBLAS than on CPU, so exact
  equality isn't expected);
- the final uint8 image, reporting the max absolute difference on failure;
- an empty grid, which must be exactly all-zero and identical on both devices;
- the sparse fixture, which must match.

The PR reports a measured heat max abs diff of 1.192e-07 and uint8 diff of 0 on
an RTX 5080 (torch 2.14.1+cu130). CI is CPU-only, so these skip there.

## GitHub Actions (`.github/workflows/ci.yml`)

Matrix: Python **3.10** and **3.12**, CPU-only torch. Steps:

1. Install CPU torch + the package with `[dev]`.
2. Import smoke: `python -c "import spike_viz; print(spike_viz.__version__)"`.
3. Golden fixture load: `load_axon_export('fixtures/axon-encoder/rate/tiny_synthetic')`.
4. `pytest -q -rs`.

A separate `rust` job ([#56](https://github.com/rmems/spike-viz/pull/56)) runs on `ubuntu-latest` with `dtolnay/rust-toolchain@stable` and `Swatinem/rust-cache@v2`, then `cargo test --workspace` (CPU only).

## Repo hygiene

- `AGENTS.md` (agent rules), `CLAUDE.md` (agent command table and architecture map, added in [#52](https://github.com/rmems/spike-viz/pull/52)) and `REVIEW.md` (local gate before merge).
- `.coderabbit.yaml` review config and `.qlty/` config are checked in.

---

*Refreshed 2026-10-25 by Wiki Keeper (Grok Bot) from code at `main` @ [`4bebbdf`](https://github.com/rmems/spike-viz/commit/4bebbdf) (package `0.1.0a0`).*
