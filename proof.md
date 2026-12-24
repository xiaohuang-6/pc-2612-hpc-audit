# PC-2612: Multi-Shard Computational Audit & Parameter-Sweep Dataset (Partial Result)

**Problem:** `PC-2612` — *Pfaffian versus anti-Pfaffian ground state of the second-Landau-level Coulomb Hamiltonian with Landau-level and sub-band mixing*  
**Field:** `condensed_matter`  
**Submission type:** Machine-verified **partial computational result / archive audit** (does **not** claim to resolve `PC-2612`).

---

## 1. Problem Scope and Honest Boundary

> At ν = 5/2 in a clean GaAs two-dimensional electron system, both spin branches of the lowest orbital Landau level are filled in the noninteracting limit and the active first excited orbital level is half filled. Within that isolated level, particle–hole conjugation makes the Moore–Read Pfaffian and its conjugate, the anti-Pfaffian, energetically equivalent if either is selected. Virtual excitations to other Landau levels and transverse subbands can change the competition. For specified GaAs quantum-well confinement and Zeeman splitting, determine the thermodynamic ground-state order with spinful Landau-level and subband mixing retained. Establish the ranges of Coulomb-to-cyclotron energy ratio and confinement for which the Pfaffian or anti-Pfaffian is stable, and identify where another phase wins or the bulk gap closes. Compare the result with the contradictory selections obtained from finite-width perturbation theory and from calculations with more complete orbital mixing at zero width.

**What this submission establishes:**
1. Lossless, SHA-256-indexed archive of `6` completed simulation/sweep shard(s) (`3072` total records; solver source `data/solve.py.gz`; zero non-finite entries; `0` reported failures where tracked; `0/0` unique seeds where recorded).
2. Independent pure Python 3 standard-library recomputation (`verify.py` / `verify.sh`) of exact manifest checksums, byte lengths, schema integrity, record counts, and **all `3` numeric summary fields** (`min`, `max`, `mean`, `std`, `count`), plus `3/3` fail-closed tamper rejections.

**What remains open (not claimed here):**
For ν = 5/2 in clean GaAs with specified quantum-well confinement and Zeeman splitting, find the thermodynamic ground state with spinful Landau-level and subband mixing, map where Pfaffian, anti-Pfaffian, or another phase wins (or the bulk gap closes) vs Coulomb/cyclotron ratio and confinement, and compare with prior finite- and zero-width cases.

*(Important scope note: This archive provides reproducible numerical output and statistical diagnostics from our own standalone solver `data/solve.py.gz`. It does not replace full convergence studies, experimental measurements, self-consistent first-principles calculations, or analytical proofs required to close `PC-2612`.)*

---

## 2. Archived Shards and Provenance

| Compressed Shard | Schema | Records |
|---|---|---:|
| `results_0.json.gz` | `samples` | 512 |
| `results_1.json.gz` | `samples` | 512 |
| `results_2.json.gz` | `samples` | 512 |
| `results_3.json.gz` | `samples` | 512 |
| `results_4.json.gz` | `samples` | 512 |
| `results_5.json.gz` | `samples` | 512 |

- Total records verified: **`3072`**
- Compressed `data/` footprint: **`1381.9 KB`** (lossless `gzip -9 -n`, `mtime = 0`)
- Solver metadata sample: `{"pc": 2612, "task": 0, "target": 512}`

---

## 3. Exact Recomputed Summary Statistics

All entries below are recomputed directly from the compressed JSON shards by `verify.py` (relative tolerance `1e-9`; full field table in `summary.json`).

| Field | Count | Min | Max | Mean | Std |
|---|---:|---:|---:|---:|---:|
| `n` | 3072 | 32 | 96 | 64 | 26.1279 |
| `parity_error` | 3072 | 4.5955e-18 | 2.0613e-17 | 9.7727e-18 | 1.9663e-18 |
| `width` | 3072 | 0 | 8 | 4 | 2.31392 |

---

## 4. Independent Verification

Run `bash verify.sh` (pure Python 3 standard library, zero external dependencies). It verifies:
1. Exact `gz_sha256`, `gz_bytes`, `raw_sha256`, and `raw_bytes` for every artifact in `data/manifest.json`.
2. Zero `NaN`/`Inf` values, schema consistency, record counts, failure totals, and seed uniqueness across all `6` shards.
3. Exact recomputation of all `3` numeric fields in `summary.json`.
4. Fail-closed rejection of `3/3` tamper tests (`bad_manifest_sha`, `perturbed_count`, `perturbed_stat`).

---

## 5. Sources (from problem definition)

- *Fractional quantum Hall effect at the filling factor $ν=5/2$*, Encyclopedia of Condensed Matter Physics, 2nd edition (2023) — https://arxiv.org/abs/2208.07908 [posed]
- *Non-Abelian quantum Hall states at strong Landau level mixing: finding anyons with first-principles AI*, arXiv, (2026) — https://arxiv.org/abs/2610.18967 [progress]
- *Non-Abelian quantum Hall states at strong Landau level mixing: finding anyons with first-principles AI*, arXiv, (2026) — https://arxiv.org/abs/2610.18967 [restated as open]
