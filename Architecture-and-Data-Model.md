# Architecture and Data Model

The Workbench is a Magento Admin and storefront module with a bounded OpenSearch Search Relevance integration. It keeps decision state in Magento and provider credentials in OpenSearch.

## Component map

| Layer | Responsibility |
| --- | --- |
| Admin controllers and block | Workflow navigation, forms, permissions, and view data |
| Query snapshot services | Source reads, privacy filtering, deterministic selection, approval |
| Baseline capture | Capture the native Mage-OS mapped request and index evidence |
| Candidate services | Compile and validate bounded field boosts |
| Judgment services | Human queue, LLM envelope, polling, states, calibration, overrides |
| Experiment services | Remote resource materialization and local evidence calculation |
| Activation services | Freshness checks, append-only events, current-state pointer |
| Storefront mapper plugin | Apply the live bounded transformation to quick search |
| Toolbar bridge | Preserve default Relevance ordering on the search result page |
| Cron | Prepare local drafts and poll submitted runs |
| Acceptance validators | Validate private Phase 2 evidence records without side effects |

## Data flow

```text
Magento search_query rows
        |
        v
Immutable approved snapshot
        |
        v
Native Mage-OS baseline + physical index evidence
        |
        v
Bounded field-boost candidate
        |
        v
Human or calibrated effective judgment
        |
        v
Search Relevance experiments + local NDCG evidence
        |
        v
Explicit evidence acceptance
        |
        v
Fresh index check + append-only activation
        |
        v
Storefront quick-search transformation
```

Every arrow requires compatible identities. Later records do not silently follow mutable upstream state.

## Canonical identity

The Workbench uses canonical JSON and SHA-256 to bind previews, snapshots, templates, candidates, judgments, experiments, proposals, activation evidence, and private acceptance records.

Hashes are evidence identities, not secrets. A hash match confirms that the compared canonical content is identical. It does not prove the content is truthful, approved, representative, or suitable for production.

## Thirteen Magento tables

| Table | Purpose |
| --- | --- |
| `osrw_merchant_review` | Saved guided review, ratings, ownership, and workflow revision |
| `osrw_snapshot_schedule` | Approved draft-preparation policy and due state |
| `osrw_query_snapshot` | Draft and approved snapshot header |
| `osrw_query_snapshot_entry` | Query entries and curated metadata |
| `osrw_index_evidence` | Alias, physical index, mapping, settings, shards, and count |
| `osrw_search_configuration` | Baseline and candidate templates and transformations |
| `osrw_human_rating` | Human ratings, effective LLM values, and overrides |
| `osrw_judgment_run` | Human or LLM run, envelope, states, result, and calibration |
| `osrw_experiment` | Immutable experiment inputs and evidence |
| `osrw_proposal` | Canonical review-only evidence package |
| `osrw_live_activation` | Append-only apply and rollback events |
| `osrw_live_state` | Current activation pointer and version per store |
| `osrw_audit_event` | Append-only actor, action, result, and correlation records |

The schema contains no connector credential, provider token, raw vector, arbitrary query DSL, or general-purpose secret field.

## Store isolation

Artifacts persist a stable numeric store ID. Admin labels resolve the current name while retaining the ID.

Catalog focus is stored in the authenticated Admin session. It filters rows before rendering and preselects the chosen store for new work. It does not change another administrator's session or Magento search configuration.

Same-store checks apply again on the server when creating candidates, judgments, experiments, proposals, activation events, and rollback events. UI filtering is not the security boundary.

## Native baseline capture

The storefront baseline starts frontend store emulation and executes the Mage-OS `quick_search_container` twice with different sentinels. A late mapper plugin records the unchanged mapped request before any active Workbench transformation reaches the real storefront request.

The template compiler permits only the paths where sentinel one changes to sentinel two. Reserved-token collisions, partial collisions, missing sentinels, and unrelated request differences fail with exact JSON pointer paths.

The first five approved queries render and execute the compiled template. Evidence stores query and request hashes, not raw query text.

## Index evidence

The baseline freezes:

- alias and one physical index;
- OpenSearch index UUID;
- mapping SHA-256;
- settings SHA-256;
- primary-shard boundaries;
- document count;
- capture time and evidence SHA-256.

A reindex, alias switch, mapping change, settings change, shard change, or document-count change invalidates dependent work.

## Remote ownership

Search Relevance resources receive deterministic names and local bindings. Reuse requires an exact read-back match.

The module can create owned evaluation resources. It cannot delete them through the Admin application. This keeps uninstall and cleanup from silently crossing system boundaries.

## Live-state transaction

Activation and rollback append an immutable event and update one `osrw_live_state` pointer in the same database transaction. Each event retains the prior activation UUID.

The mapper plugin reads this pointer once per storefront request. Missing or invalid state returns the unchanged native query.

## Main source locations

- Admin shell: `view/adminhtml/templates/workbench.phtml`
- Admin presentation: `view/adminhtml/web/css/workbench.css`
- Admin behavior: `view/adminhtml/web/js/workbench.js`
- Workflow view data: `Block/Adminhtml/Workbench.php`
- Query capture: `Plugin/OpenSearch/CaptureMappedQuery.php`
- Store context: `Model/Admin/StoreContext.php`
- LLM preview: `Model/Judgment/LlmRunPreviewService.php`
- LLM runtime policy: `Model/Judgment/LlmRunStatePolicy.php`
- Experiment evidence: `Model/Experiment/ExperimentEvidenceService.php`
- Activation: `Model/Activation/LiveActivationService.php`
- Storefront transformation: `Model/Activation/LiveQueryApplier.php`
- Schema: `etc/db_schema.xml`
- Permissions: `etc/acl.xml`
