# freebird.reference-output-layer.f-05-01

Module release **1.3.0** (tag `v1.3.0`).

This repository is the home for all versions of this module.
Track issues across versions at https://github.com/FreeBIRDHub/freebird.reference-output-layer.f-05-01/issues.

## Content

From v1.1.0 this module carries the ECB content for its report: the module that the BIRD release
`REL_RD20260301_CT202610291646` (FINREP 4.3, SM Cubes 2.0) generated, which `freebird.workspace.finrep-all`
pins. It was published until now as [`freebird.reference-output-layer.f-05-01-ecb`](https://github.com/FreeBIRDHub/freebird.reference-output-layer.f-05-01-ecb) v1.0.0 (commit `7dc15cf6ba2217993123c3f5c424f55035265622`), now archived.
Every artefact is byte-identical to that commit; only the module's own name and the names of renamed
dependencies changed.

Versions up to v1.0.0 carry this module's earlier content, from the eil67 line.
Only `freebird.report-release.corep_finrep`, now archived, pinned them.

## Dependencies

| Module | Version | Commit |
| --- | --- | --- |
| [`freebird.reference-definition-extensions.shared`](https://github.com/FreeBIRDHub/freebird.reference-definition-extensions.shared) | `v1.3.0` | `36716f8864a9` |
| [`freebird.reference-definitions.shared`](https://github.com/FreeBIRDHub/freebird.reference-definitions.shared) | `v1.3.0` | `7dff279229ec` |
| [`freebird.report-template.f-05-01`](https://github.com/FreeBIRDHub/freebird.report-template.f-05-01) | `v1.3.0` | `5ce96bcaee41` |
| [`freebird.semantic-integrations.f-05-01`](https://github.com/FreeBIRDHub/freebird.semantic-integrations.f-05-01) | `v1.3.0` | `33861e398914` |

## Import

Import this repository at tag `v1.3.0` with SMCubes Studio's GitHub workspace import.
The root manifest selects this module and its immediate dependencies; Studio resolves the rest recursively.
Artefact paths in `module.json` are relative to this repository root.
