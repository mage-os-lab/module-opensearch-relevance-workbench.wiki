# Current Status and Roadmap

The Workbench is ready for private review. It is not production qualified, and no current evidence authorizes a merchant rollout.

This page retains the earlier review roadmap. For the current published implementation and verification, see the [release notes](https://github.com/mage-os-lab/module-opensearch-relevance-workbench/blob/main/CHANGELOG.md) and [CI](https://github.com/mage-os-lab/module-opensearch-relevance-workbench/actions).

## Historical status at 2026-09-02

| Area | Status | What remains |
| --- | --- | --- |
| Phase 0, contract | Human workflow qualified; LLM candidate characterized | Accept or reject an exact supported runtime while preserving compatibility and clean-port boundaries |
| Phase 1, human workflow | Private-lab complete | Preserve the verified human workflow while later gates remain open |
| Phase 2, bounded LLM workflow | Application implemented; runtime is a review candidate | Complete exact provider, merchant, operations, artifact-owner, external-inventory, and final-decision evidence |
| Phase 3, activation and rollback | Technical gates complete | Run the observation protocol with a real merchant operator in an approved environment |
| Phase 4, advanced tuning | Not authorized | Requires a separate product decision and scope |

## Completed product boundary

The current implementation provides:

- readiness and store-focused Admin workspace;
- immutable query snapshots with privacy rejection;
- native Mage-OS baseline capture;
- one bounded field-boost transformation;
- stock and Hybrid lexical-stage integration;
- human judgments;
- bounded LLM preview, authorization, submission, polling, normalization, calibration, and effective-label selection;
- Search Relevance experiment materialization with exact owned-resource bindings;
- NDCG@10, coverage, known-item guardrails, and product movement evidence;
- explicit winner acceptance;
- content-addressed evidence export;
- guarded live activation and append-only rollback;
- multi-store isolation;
- least-privilege runtime contract;
- lifecycle and no-data-removal uninstall rehearsal.

## Phase 2 classification

The explicitly reviewed runtime remains `REVIEW_CANDIDATE`.

The local no-spend acceptance chain proves that the bounded workflow can:

- create an exact envelope;
- enforce authorization and local envelope bounds while recording cost estimates;
- bind a model, prompt, query set, and expected output schema;
- reject malformed, ambiguous, over-budget, or stale evidence;
- normalize and calibrate deterministic judgments;
- preserve exact artifacts for review.

It does not prove an external provider call, provider availability, model quality on merchant data, commercial terms, or production capacity.

## Open Phase 2 gates

Before an official Phase 2 decision, complete and review:

1. immutable OpenSearch image, plugin, JAR, Java, operating-system, and base-image inventory;
2. explicit licensing and redistribution assessment;
3. external provider, model, endpoint, and regional availability evidence;
4. a bounded provider-backed acceptance run with exact cost ceiling;
5. merchant-authored relevance review on representative queries;
6. calibration evidence showing when provider judgments agree or disagree with merchant labels;
7. operations owner, monitoring expectations, incident path, and tested runtime rollback;
8. security verification using the least-privilege role;
9. restart and persistence verification against the exact reviewed artifact;
10. a complete machine-readable evidence manifest;
11. explicit final classification: accepted, rejected, or retained as a review candidate.

## Phase 3 remaining work

The activation machinery has passed technical tests and private-lab execution. Remaining work is human and operational:

- review a representative WANDS and merchant query sample;
- agree on acceptable known-item and category-query guardrails;
- observe activation and rollback with the intended operations owner;
- verify storefront behavior across Hyva and GraphQL on the exact catalog;
- document an incident rehearsal and recovery time;
- decide whether the bounded field-boost product is valuable enough for a production pilot.

## Phase 4 boundary

Advanced tuning is intentionally outside the current product:

- arbitrary query DSL;
- synonyms and query rules;
- analyzers and mappings;
- index or alias management;
- embedding or encoder selection;
- dense-query construction;
- Hybrid fusion weights;
- generation or answer synthesis;
- automated live optimization.

Any of these would expand risk, permissions, test surface, and operator responsibility. They require a separate approved plan rather than an incremental extension of the existing candidate grammar.

## Recommended next review

1. Complete a fresh WANDS snapshot, baseline, and small candidate on the Hybrid store.
2. Have a merchant reviewer label a bounded representative query set.
3. Run the no-spend LLM path against the same frozen evidence.
4. Compare human and deterministic effective labels.
5. Perform one guarded activation and rollback in the private lab.
6. Close the machine-readable Phase 2 evidence manifest.
7. Decide whether to authorize a capped provider-backed run.

The next decision should be based on exact review evidence, not on the existence of a large catalog or a technically successful deployment.
