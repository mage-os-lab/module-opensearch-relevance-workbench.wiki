# Merchant Workflow

The Workbench is organized around one relevance decision at a time. Every step preserves enough identity to reject stale or mixed evidence later.

## Before you begin

Choose one store view and one review objective. Record the operator, reviewer, date window, expected search engine, and starting storefront state.

Use **Catalog focus** to isolate that store in the Admin workspace. Store histories remain labeled with both the current name and stable numeric ID, such as `WANDS (#2)`. **All store views** is an audit view, not a good default for creating a new review cycle.

Stop before continuing if:

- the wrong store is selected;
- the active engine differs from the planned engine;
- a catalog generation or reindex is still changing the physical index;
- the current storefront state is not understood;
- the operator sees data belonging to another store in a focused view.

## 1. Readiness

Run **Read-only preflight**.

Confirm:

- configured search engine;
- OpenSearch version and installed capabilities;
- human workflow readiness;
- LLM workflow readiness when the reviewed private-lab path is intended;
- evaluation scope;
- current live state for the selected store.

Stock OpenSearch uses the native storefront request. Hybrid reports `HYBRID_NATIVE_CANDIDATE`, which means the Workbench is evaluating the lexical candidate input rather than the complete fused result pipeline.

Reason codes are blockers, not decorative warnings. Resolve the environment or capture a fresh baseline before proceeding.

## 2. Snapshot

Choose an exact date window and preview recent Magento `search_query` rows.

The preview applies popularity, positive-result, zero-result, total-size, redirect, and privacy policies. It normalizes accepted text and records the exact source high-water boundary.

Review:

- selected terms;
- zero-result terms;
- exclusions and reason codes;
- privacy-rejected values;
- source and selected counts;
- optional merchant-curated category or brand metadata.

Approval submits the exact preview SHA-256. If the preview changed, approval fails and a new preview is required.

An approved snapshot is immutable. Reapproving the same content returns the existing identity.

## 3. Tune

Capture the stock baseline from Mage-OS. The module uses two sentinel requests to find only the locations where the search term changes. Any other request variance blocks capture.

Baseline capture freezes:

- target alias and physical index;
- index UUID;
- mapping and settings hashes;
- shard boundaries and document count;
- exact request template;
- mapped searchable-field registry;
- five validation searches.

Build a candidate by selecting fields already present in that captured query. Each boost must be between `0.1` and `20.0`. Version 1 cannot add query structures or arbitrary JSON.

The candidate is persisted only after all five validation searches complete against the frozen index.

## 4. Judge with humans

A normal human queue uses five queries at depth ten. A calibration queue uses twenty queries.

The queue shows the de-duplicated union of baseline and candidate results with product name, SKU, baseline rank, and candidate rank. The reviewer assigns:

- `0` for not relevant;
- `0.5` for partially relevant;
- `1` for relevant.

Save only after every displayed pair has a rating. Partial forms and changed identities are rejected.

The judgment set records the reviewer, query hash, document ID, index evidence, and rating time. It is immutable.

## 5. Judge with an LLM

Use this path only in an approved private lab. The sequence is described fully in [Human and LLM Judgments](Human-and-LLM-Judgments).

The short version:

1. complete the independent human reference before exposing provider results;
2. preview the exact LLM envelope;
3. inspect model, provider, prompt, disclosed fields, limits, cache identity, and maximum spend;
4. separately authorize that exact envelope within five minutes;
5. submit once;
6. observe processing and terminal state;
7. calibrate against the frozen human set;
8. inspect disagreements and save explicit human overrides.

Only a calibrated effective judgment can influence a winner decision.

## 6. Compare

Select one compatible approved snapshot, baseline, candidate, and eligible judgment.

The Workbench creates or exactly reuses the owned Search Relevance resources, polls the experiments, validates their remote identities, and computes the decision evidence locally.

Inspect:

- baseline NDCG@10;
- candidate NDCG@10;
- delta;
- judged coverage;
- known-item regressions;
- moved, added, and dropped products;
- stale or unavailable product context;
- reason codes and eligibility.

The default winner gate requires complete coverage, no known-item regression, and an NDCG improvement of at least `0.01`. LLM evidence must also be calibrated.

Explicitly accepting a winner accepts only this offline evidence. It does not change storefront search.

## 7. Export evidence

An accepted winner can be exported as canonical, content-addressed JSON. The package contains the candidate transformation, evidence identities, aggregate evidence, and warnings. It excludes approved query text.

The export is review only. It is not an import format and cannot be edited into a live configuration.

## 8. Activate

Activation requires its own permission and action. The service reloads the accepted experiment, checks every persisted hash, captures fresh index evidence, and rejects stale state.

When the gate passes, the Workbench appends an `APPLY` event and updates that store's current-state pointer. An already-live candidate cannot be applied again.

For Hybrid, the activated field boost changes only the native lexical candidate input. The rest of Hybrid remains unchanged.

## 9. Roll back

Rollback appends a `ROLLBACK` event and restores the exact state replaced by the current event. If no earlier Workbench state existed, rollback restores stock search.

Rollback does not erase the activation event or delete evidence. Repeated rollback acts as an audited undo chain.

## Scheduled drafts

An approved schedule can prepare a local query-snapshot draft every fifteen minutes when due. Cron cannot approve it or move the workflow forward.

## Cleanup preview

The cleanup area inventories locally bound remote resources, reads each one, and verifies exact type, name, owner, and content identity. It reports whether deletion would be eligible.

There is no remote-delete action in the module.

## What a completed review means

A completed review means the exact evidence cycle is understandable and internally consistent. It does not prove revenue lift, production capacity, merchant agreement, provider acceptance, or production readiness.
