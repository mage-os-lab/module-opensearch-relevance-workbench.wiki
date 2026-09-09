# Hybrid Search Integration

The Workbench supports Mage-OS OpenSearch Hybrid without taking ownership of the Hybrid engine.

## Evaluation boundary

When `mageos_opensearch_hybrid` is configured, preflight reports:

```text
HYBRID_NATIVE_CANDIDATE
```

This identifies the stage the Workbench can safely evaluate and change: the native lexical top-100 candidate and score input used by Hybrid fusion.

## What the Workbench owns

- capture of the native Mage-OS mapped query;
- bounded normalization of its evaluation window;
- candidate field boosts within fields already present in that query;
- Search Relevance experiments for baseline and candidate native results;
- human or calibrated judgment evidence;
- the persisted field-boost activation applied to the native query at request time.

## What remains owned by Hybrid

- active generation identity and lifecycle;
- encoder and embedding model;
- product embeddings;
- dense query construction;
- correctness and embedding consumers;
- fusion weights;
- search pipeline and final result combination;
- availability and fallback behavior outside the lexical query transformation.

The Workbench does not activate a Hybrid generation, change an encoder, rewrite vectors, edit fusion, or replace the final result pipeline.

## Baseline capture

Hybrid exposes two relevant mapped routes:

- a candidate route that maps a 100-result lexical request;
- a known-item fallback that maps the storefront's requested result window.

The Workbench normalizes only the paging size to its bounded 12-result evaluation window before comparing and compiling the template. Fields, filters, aggregations, query structure, target index evidence, and other mapped content remain intact.

Two collision-resistant sentinels are still required. Only paths that change with the sentinel may become `{{queryText}}`. Any unrelated request variance fails capture.

## Candidate execution

Candidate construction changes boosts only in recognized `fields`, `match`, `match_phrase`, and `match_phrase_prefix` structures already present in the captured request.

The candidate is validated through five bounded searches against the frozen physical index before it can appear as runnable.

## Runtime activation

At storefront query time, the Workbench mapper plugin reads the selected store's live Workbench state once. If a valid `FIELD_BOOST` activation exists, it applies that boost to the mapped quick-search request before Hybrid uses the lexical result as an input.

Any missing, unreadable, stale, or invalid state returns the unchanged Mage-OS query. GraphQL and other request types are not changed by the live storefront activation.

## Toolbar ordering bridge

Magento can configure the quick-search toolbar before the search-result block has declared Relevance. Without a bridge, the early pass can cache Product Name ascending even though the selector later displays Relevance.

The frontend bridge applies only to `catalogsearch_result_index`:

- no explicit order uses Relevance descending from the first collection pass;
- explicit Product Name remains available;
- explicit Price remains available;
- explicit ascending Relevance remains available;
- category and advanced-search behavior remain unchanged.

This bridge does not rewrite the OpenSearch query. It ensures Magento displays the score order returned by the stock or activated query.

## Store and generation identity

Every snapshot, baseline, candidate, judgment, experiment, proposal, and live-state event remains store scoped. A candidate created for one store or physical index cannot be reused for another.

Before any WANDS or other multi-store calibration:

1. select the exact store through Catalog focus;
2. verify that store's active Hybrid generation is complete and healthy;
3. confirm the current physical index and document count;
4. create a new store-specific query snapshot;
5. capture a fresh baseline;
6. create a new candidate;
7. create a new human reference.

Do not reuse Default Store View evidence for WANDS or another store.

## Required checks before claiming Hybrid evidence

- Workbench and Hybrid modules are enabled.
- `catalog/search/engine` is `mageos_opensearch_hybrid`.
- preflight reports `HYBRID_NATIVE_CANDIDATE`.
- the intended store has a complete active generation.
- Hybrid work and dead-letter queues are empty.
- the physical index and index-evidence hash are fresh.
- the result window is bounded and consistent.
- no generation, embedding, fusion, or pipeline setting changed during the test.

## What installed evidence proves

Installed acceptance proves native candidate-stage capture, bounded template execution, field-boost application, toolbar ordering, Hyva rendering, and fail-open behavior.

It does not prove end-to-end Hybrid ranking lift, dense-retrieval quality, million-product coverage, merchant agreement, revenue impact, or production capacity.
