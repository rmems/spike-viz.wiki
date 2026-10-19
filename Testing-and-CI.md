# Testing and CI

## Running tests

```bash
pytest -q          # CPU; CUDA-marked tests auto-skip without a GPU
pytest -q -rs      # what CI runs (shows skip reasons)
```

`tests/conftest.py` skips every test marked `@pytest.mark.cuda` when
`torch.cuda.is_available()` is false (or torch fails to import). The `cuda`
marker is declared in `pyproject.toml`.

## Suite (test functions per file at `7a99053`)

| File | Tests | Covers |
|------|------:|--------|
| `test_import.py` | 1 | package import / version |
| `test_io.py` | 15 | `load_sparse`, `load_dense`, `sparse_to_dense` |
| `test_export.py` | 14 | `load_axon_export`, meta validation, fixtures |
| `test_render.py` | 11 | `render_raster` (incl. zero-amp events stay visible) |
| `test_bloom.py` | 13 | `bloom_raster` CPU path |
| `test_cuda.py` | 1 | CUDA bloom path (skipped without GPU) |
| `test_caption.py` | 13 | `provenance_caption` and sidecars |
| `test_hero.py` | 21 | Rate vs Poisson hero + triptych |
| `test_direction_ring.py` | 13 | `render_direction_ring` |
| `test_gallery.py` | 10 | `render_encoder_gallery` (some parametrized) |

## GitHub Actions (`.github/workflows/ci.yml`)

Matrix: Python **3.10** and **3.12**, CPU-only torch. Steps:

1. Install CPU torch + the package with `[dev]`.
2. Import smoke: `python -c "import spike_viz; print(spike_viz.__version__)"`.
3. Golden fixture load: `load_axon_export('fixtures/axon-encoder/rate/tiny_synthetic')`.
4. `pytest -q -rs`.

## Repo hygiene

- `AGENTS.md` (agent rules), `CLAUDE.md` (agent command table and architecture map, added in [#52](https://github.com/rmems/spike-viz/pull/52)) and `REVIEW.md` (local gate before merge).
- `.coderabbit.yaml` review config and `.qlty/` config are checked in.

---

*Refreshed 2026-10-19 by Wiki Keeper (Grok Bot) from code at `main` @ [`7a99053`](https://github.com/rmems/spike-viz/commit/7a990535d5a46a29a690c4350af09e2e674d2dd9) (package `0.1.0a0`).*
