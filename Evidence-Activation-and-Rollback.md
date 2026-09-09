# Evidence, Activation, and Rollback

The Workbench treats offline evidence, merchant acceptance, storefront activation, and rollback as different states.

## Experiment inputs

One experiment requires compatible immutable identities for:

- approved query snapshot;
- stock baseline;
- candidate configuration;
- human or calibrated effective judgment;
- store view;
- physical index and complete index evidence;
- result depth, metric, and guardrails.

Mixing stores, indexes, snapshots, or uncalibrated provider evidence fails closed.

## Owned remote resources

The experiment materializes or exactly reuses seven Search Relevance resources:

1. query set;
2. baseline search configuration;
3. candidate search configuration;
4. imported pointwise judgment;
5. pairwise experiment;
6. pointwise baseline experiment;
7. pointwise candidate experiment.

Every resource has a deterministic local binding. Before reuse, the Workbench reads the remote resource and compares type, name, identity, and source content. A mismatch blocks the run.

## Local decision gate

The primary metric is NDCG@10. Coverage and known-item behavior are guardrails.

The default classification order is:

1. `STALE` if index evidence changed;
2. `PARTIAL` if judged coverage is below `1.0`;
3. `INCONCLUSIVE` if a known-item query regressed;
4. `INCONCLUSIVE` if NDCG improvement is below `0.01`;
5. `EXPLORATORY` if otherwise qualified evidence still needs merchant acceptance or LLM calibration;
6. `WINNER` only after judgment eligibility and explicit acceptance.

Offline relevance evidence is not revenue evidence.

## Movement evidence

The evidence view reconstructs baseline and candidate result lists by document ID. It labels products as moved, added, or dropped and keeps known-item regressions visible.

If a product has since disappeared, historical evidence remains readable as `Product unavailable`. That catalog drift makes the evidence stale and blocks proposal creation or activation until the workflow is recaptured.

## Acceptance

Accepting a winner records the administrator and time against the exact experiment. It means the reviewer accepts that offline result as eligible for a separate activation decision.

Acceptance does not:

- change storefront search;
- import an evidence file;
- mutate OpenSearch aliases or pipelines;
- authorize provider work;
- authorize deployment;
- prove production readiness.

## Evidence package

An accepted winner can be exported as canonical, content-addressed JSON.

The export includes:

- exact candidate transformation;
- snapshot, baseline, candidate, judgment, experiment, and index identities;
- aggregate evidence;
- warnings;
- artifact SHA-256.

It excludes approved query text and declares itself review only. There is no import endpoint. Editing the downloaded JSON cannot change storefront search.

## Activation gate

Activation is protected by `Activate and Roll Back Live Configuration` and requires a new POST action.

Immediately before writing live state, the service requires:

- experiment state `ACCEPTED`;
- evidence eligibility `WINNER`;
- accepting administrator and time;
- exact persisted baseline, candidate, and experiment hashes;
- matching store and parent baseline;
- matching target alias and physical index;
- fresh index evidence equal to the frozen baseline evidence;
- a candidate that is not already live.

If any check fails, no live state is written.

## Live event

A successful apply appends one `APPLY` event and advances the selected store's current-state pointer in the same database transaction.

The event records:

- store ID;
- accepted experiment;
- candidate UUID and SHA-256;
- bounded transformation;
- target alias;
- index-evidence SHA-256;
- actor and time;
- previous activation UUID.

The current candidate is removed from actionable choices so a duplicate apply cannot create a meaningless rollback predecessor.

## Storefront query application

The mapper plugin reads the current activation once per request. It applies `FIELD_BOOST` only to the qualified `quick_search_container` query and only in query structures captured and validated earlier.

The plugin cannot introduce an index, script, pipeline, filter, or arbitrary clause. GraphQL and other mapper request types remain unchanged.

Missing, unreadable, or invalid activation state returns the unchanged Mage-OS query.

## Rollback

Rollback appends a `ROLLBACK` event. It never edits or deletes the previous event.

The new event restores the exact transformation and state pointer replaced by the current event. When no earlier Workbench state exists, it restores stock search.

Because each event records its predecessor, another rollback acts as an audited undo.

## Two different rollbacks

Do not confuse:

- **live-search rollback**, which restores the previous Workbench field-boost state;
- **runtime rollback**, which changes the OpenSearch image or plugin runtime.

They have different owners, evidence, blast radius, and approval boundaries.

## Cleanup boundary

The module exposes a preview of bound remote resources. It checks exact identity and reports reason codes.

It has no remote delete controller. Module disable, uninstall, live-search rollback, and runtime rollback do not authorize remote deletion.
