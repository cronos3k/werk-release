# Licensing

werk is split deliberately: the **format** is kept maximally open, and the
**reference implementation** maximally adoptable. Everybody can use werk, for
anything, including in closed and commercial products.

| Part | Licence |
|---|---|
| **Code** — reference core (`core/`), single-file loaders (`loaders/`), libraries (`libs/`), bindings (`bindings/`), store/pipeline/retarget/tools, host plug-ins (`plugins/`), test harnesses (`tests/`, `gauntlet/`) | **Apache-2.0** — see [`LICENSE`](LICENSE) |
| **Specification & documents** — `spec/`, `MANIFESTO.md`, `WHITEPAPER.md`, `SPEC-3D-ENTITY.md`, each profile's `*.md` under `profiles/`, `docs/`, `results/`, `paper/` | **CC-BY-4.0** — see [`LICENSE-CC-BY-4.0.txt`](LICENSE-CC-BY-4.0.txt) |
| **Conformance fixtures & sources** | Per file as stated: public-domain **CC0** sources (`fixtures/sources/`, see `CC0-FIXTURES.md`). Each package additionally carries a `core.license` node describing its own *content* licence. |
| **Third-party vendored material** | Keeps its own terms, unchanged: `tools/vhacd/` (`VHACD.h`), `tools/mikktspace/`, and the Khronos and CMU test data under `retarget/testdata/` — see the READMEs beside each. |

## Why these two

- **Apache-2.0** is permissive — use, modify, redistribute, embed in closed or
  commercial software, no copyleft obligation — and it adds an **explicit,
  irrevocable patent licence** from the authors to every user. Adopting werk
  therefore carries no patent risk from the authors, which matters for a format
  meant to become a universal substrate.
- **CC-BY-4.0** keeps the specification free for **anyone to implement** in any
  language, under any licence, with only attribution required. It is consistent
  with the open-access paper (DOI 10.5281/zenodo.24451043, CC BY 4.0).

## Resolving the earlier record

This supersedes `LICENSE-PENDING.md`. The inconsistencies it recorded are
resolved: `core/Cargo.toml` and `store/pyproject.toml` now declare
`Apache-2.0`. The per-package `core.license` content nodes are unchanged
(they describe content, not this repository's code).

## Trademark

"werk" and ".werk" are used to identify the project and conformant
implementations. The copyright licences above do not grant rights in the name
(Apache-2.0 §6). A separate naming/conformance policy may accompany the project;
it does not restrict use of the code or the format under the licences above.

Copyright 2026 Gregor Hubert Max Koch and the werk authors.
