# CR-TNT-CAT-05 — Align allocation validator to OpenDEAM v0.9.3

**Status:** Proposed (this PR)

## Context

The OpenDEAM root-model allocation for Tenet has been projected from the
published `v0.9.3` release by the validated receiver (PR #9). The catalogue's
reusable allocation validator, local Gate 2, dependency manifest and
documentation must now agree with that root-model release.

## Change

- Pin the reusable `validate-against-model.yml` workflow to implementation
  commit `6c527202c9ca6165fab82eb5520d85b4c0b784d5`.
- Set its `model_ref` and the dependency manifest's `root_model_pin` to
  `v0.9.3`.
- Make local Gate 2 require the exact pointer version `v0.9.3`, in addition
  to validating the pin's syntax and the Tenet allocation identity.
- Align README and Foundations references with OpenDEAM `v0.9.3`.

## Version boundary

The root-model pin is independent of the OpenDEA metamodel release.
`metamodel_pin: 1.0.0` and top-level `metamodel_version: 1.0.0` remain
unchanged. The reusable validator implementation SHA is also distinct from
the model release ref `v0.9.3`.

## Scope and validation

This change does not modify `metamodel-pointer.yaml`, `CATALOG.yaml`,
Tenet records, catalogue status, or Actor–Role semantics. The pointer was
projected separately by PR #9; this CR aligns the validators and their
declared pins with that projection.

Acceptance requires the allocation workflow, local pointer gate, projection
contract, catalogue freshness/schema and authorship checks to pass after
merge. A stale pointer version must fail local Gate 2 even if it is otherwise
well-formed.
