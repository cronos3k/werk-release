<p align="center">
  <img src="docs/werk-header.png" alt="werk — The File That Carries Its Interpreter Through the Ages" width="820">
</p>

# werk

**Self-carrying digital artifacts.** A werk file is hermetic (contains
everything it needs), self-describing (contains the knowledge required to
read it), self-historied (contains its own versions and the reasons for
them), and self-attributed (contains its authorship, cryptographically).

> A digital artifact should bring all its logic along for a consumer to
> use, rather than to set up painfully after the fact.

This repository is the first public release: the specification,
the reference implementation, the single-file readers, the fixtures and their
builders, every gate harness, and the recorded evidence. It was assembled from
the author's private lineage; `RELEASE-ASSEMBLY.md` says from what and how.

The measured study behind this release is published open access: **werk: The File That Carries Its Interpreter Through the Ages** (Koch & Puyam, 2026) — DOI [10.5281/zenodo.24451043](https://doi.org/10.5281/zenodo.24451043), CC BY 4.0.

## What is where

| Path | What |
|---|---|
| [MANIFESTO.md](MANIFESTO.md) | The twelve laws. Read this first. |
| [spec/](spec/) | The specification: `SPEC.md`, `MINI-SPECS.md`, the JSON schemas, the byte layouts, format definitions, writing walkthroughs. Every package carries a copy. |
| [SPEC-3D-ENTITY.md](SPEC-3D-ENTITY.md), [WHITEPAPER.md](WHITEPAPER.md) | Profile overview and the short argument. |
| [profiles/](profiles/) | Six more profiles, each defined by documents that travel in its packages (SPEC §2.2): definitions, reference readers, builders, fixtures. |
| [loaders/](loaders/) | Single-file, dependency-free readers: `werk_read.py`, `werk_read.rs`, `werk_read.c`. |
| [core/](core/) | The reference core (Rust, `werk-core`): a C ABI (`include/werk.h`), the `werkc` CLI, conformance tests. |
| [bindings/python/](bindings/python/) | Python over the core's C ABI (ctypes, no pip dependencies). |
| [store/](store/), [pipeline/](pipeline/), [retarget/](retarget/), [tools/](tools/) | The content store, the enrichment pipeline, the retargeter, helper tools. |
| [plugins/](plugins/) | Host plug-ins, each gated in the real host: Blender 4.2, GIMP 3, Unreal Engine 5.8.2 (WerkLink; 5.7 untested), Photoshop 2020 (21.0.3; 2024 self-test only), Illustrator 2020, After Effects 2020, Office 2016 (`werk-office` CLI). Results in each folder's `GATE-RESULTS.md`; overview in [plugins/README.md](plugins/README.md). |
| [libs/](libs/) | Read/write libraries: Python (package + single file, stdlib only), JavaScript (ES2017 + ES3 for ExtendScript); `werkc` release commands live in `core/`. |
| [contrib/experimental/](contrib/experimental/) | Untested contributions (Photoshop UXP plug-in). |
| [fixtures/](fixtures/) | Conformance fixtures, their builders, and their pinned hashes (`fixtures.json`, `FIXTURES.md`, `CC0-FIXTURES.md`). |
| [tests/](tests/) | The gate harnesses (`run_gate*.py`). |
| [gauntlet/](gauntlet/) | The agent-implementability protocol and the committed run records. |
| [evidence/second-lab/](evidence/second-lab/) | The independent second-laboratory data (exploratory). |
| [results/](results/), [docs/](docs/) | Per-stage result ledgers and the rulings. |
| [paper/](paper/) | The paper drafts. |
| [RELEASE-ASSETS.md](RELEASE-ASSETS.md) | Files kept out of git (large fixtures, scans), hash-pinned. |

## Profiles

Built into the reference readers: `3d-entity/1` and `image/1` (`spec/`). Carried in their own
packages, with no change to `spec/` (SPEC §2.2, §3.17, §3.18), from the ArtCraft applications:

| profile | what | folder |
|---|---|---|
| `raster-layers/1` | layered raster images (layers, masks, adjustments) | [profiles/raster-layers/](profiles/raster-layers/) |
| `vector-art/1` | vector illustrations (paths, gradients, type) | [profiles/vector-art/](profiles/vector-art/) |
| `motion-comp/1` | motion-graphics compositions (layers, keyframes) | [profiles/motion-comp/](profiles/motion-comp/) |
| `rich-document/1` | styled text documents (paragraphs, tables, pictures) | [profiles/rich-document/](profiles/rich-document/) |
| `spreadsheet/1` | workbooks (cells, formulas, cached results) | [profiles/spreadsheet/](profiles/spreadsheet/) |
| `presentation/1` | slide decks that embed other files by content | [profiles/presentation/](profiles/presentation/) |

Each folder holds the profile's definition files, a `PROFILE.md`, a reference reader and a
builder; the fixtures and their pins are in `profiles/fixtures/` and `profiles/PINS.md`.

## Build and test

```
cd core
cargo test --release            # the reference core
cargo build --release           # werk.dll / libwerk.so, used by the gates
cd ..
python tools/fetch_fixtures.py  # the large fixtures listed in RELEASE-ASSETS.md
python tests/run_gate.py        # and every other tests/run_gate*.py
```

The public-domain (CC0) fixtures and their gates (`tests/run_gate_cc0_*.py`)
need nothing outside this repository. Some clauses of other gates rebuild a
fixture from the author's own inputs; those clauses look under the directory
named by the `WERK_LAB` environment variable and report SKIP when it is unset.

The gates assume the host grants the privileges a normal developer box has:
executing freshly built binaries and filesystem access. A missing toolchain
(rustc, a C compiler, Blender, an engine) is reported **SKIP**, and a SKIP is
not a PASS. On Windows 11, Smart App Control blocks freshly compiled unsigned
binaries (`os error 4551`); those failures are the host, not the format.

## Licence

Two licences, chosen so the **format stays maximally open** and the **code is maximally adoptable** — everybody can use werk, for anything, including in closed and commercial products:

- **Code** (reference core, loaders, libraries, bindings, tools, plug-ins, harnesses) — **Apache-2.0** ([LICENSE](LICENSE)). Apache-2.0 carries an explicit patent grant from the authors, so adopting werk carries no patent risk.
- **Specification & documents** (`spec/`, `MANIFESTO.md`, `WHITEPAPER.md`, `profiles/*`, `docs/`, `paper/`) — **CC-BY-4.0** ([LICENSE-CC-BY-4.0.txt](LICENSE-CC-BY-4.0.txt)), consistent with the open-access paper.

Fixtures (CC0) and third-party vendored material keep their own terms — see [LICENSING.md](LICENSING.md).

Gregor Hubert Max Koch · Ken Gamble — 2026
