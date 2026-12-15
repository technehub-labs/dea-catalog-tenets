# Change Requests: dea-catalog-tenets

This index tracks every change request that lands on this repository.

| CR | Title | Status | Notes |
|---|---|---|---|
| [CR-TNT-CAT-01](CR-TNT-CAT-01-catalogue-foundation.md) | Catalogue foundation (kit bring-up) | Landed | Standard kit: pointer, dependencies, schema projection, gates 1-6, workflows, FOUNDATIONS, record standard. No records admitted. |
| [CR-TNT-CAT-02](CR-TNT-CAT-02-entity-dossier.md) | Entity Dossier Scaffold (Tenet) | Landed | Additive dossier merged in PR #7; no records or layout changes. |
| CR-TNT-CAT-03 | Initial Tenet population | Planned | Reserved for the evidence-gated seed population per FOUNDATIONS §7; no records admitted yet. |
| [CR-TNT-CAT-04](CR-TNT-CAT-04-opendeam-projection-receiver.md) | OpenDEAM allocation projection receiver | Landed | Exact-release event validation, canonical root projector, pointer-only PR scope and deterministic event identity; merged in PR #8. |
| [CR-TNT-CAT-05](CR-TNT-CAT-05-validator-alignment.md) | Align allocation validator to OpenDEAM v0.9.3 | Proposed (this PR) | Pin reusable validator implementation separately from model ref; enforce exact local Gate 2 pin; preserve independent OpenDEA metamodel v1.0.0. |

## Numbering

Series tag `CR-TNT-CAT-NN`, sequential. Cross-repo CRs that touch this
repository are recorded here with their home-repo identifier.
