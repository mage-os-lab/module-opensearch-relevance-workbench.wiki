# Operations and Troubleshooting

Operate the Workbench as an evidence-bearing search system. Preserve exact identities, make one bounded change at a time, and retain a tested return path.

## Deployment protocol

Before deployment:

1. identify the exact source commit and package SHA-256;
2. verify the destination host and Mage-OS root;
3. confirm maintenance, cron, consumer, queue, and indexer state;
4. wait for catalog or Hybrid generation to finish unless interruption is planned;
5. back up the installed module, database tables, configuration, and runtime identity;
6. record the current live Workbench activation for each affected store;
7. prepare and checksum the rollback archive.

During deployment:

1. enable maintenance mode;
2. stop only the consumers or scheduled work that can overlap the change;
3. install the exact artifact through an atomic directory swap or the environment's package process;
4. run `setup:upgrade`;
5. run dependency injection compilation;
6. deploy Admin static content;
7. restore the intended owner and writable permissions for generated and static paths;
8. clean relevant caches;
9. restart the required PHP and worker services;
10. disable maintenance mode.

After deployment:

```bash
php bin/magento maintenance:status
php bin/magento module:status MageOS_OpenSearchRelevanceWorkbench MageOS_OpenSearchHybrid
php bin/magento setup:db:status
php bin/magento indexer:status catalogsearch_fulltext
php bin/magento config:show catalog/search/engine
php bin/magento queue:consumers:list
```

Also verify the Admin page, one storefront search, one GraphQL search, current activation state, queue depth, cron recovery, and application logs.

## Deployment ownership pitfall

Compilation writes into generated paths. A review deployment initially failed when generated code had root ownership while compilation ran as the web user. The automatic rollback restored the previous module. The corrected deployment compiled under the intended deployment user and restored writable ownership afterward.

Treat an ownership failure as a deployment-environment problem first. Do not weaken permissions broadly or classify the source package as defective without reproducing it under the supported ownership model.

## Readiness is blocked

Check, in order:

- selected Catalog focus store;
- configured search engine;
- OpenSearch reachability and version;
- Search Relevance plugin availability;
- native request-capture support;
- Hybrid integration state when Hybrid is selected;
- physical index and document count;
- administrator permission for the intended action.

The readiness panel should expose a concrete blocker. Do not bypass the blocker by writing database state manually.

## Snapshot contains too few queries

Confirm:

- date range and store scope;
- Magento search-query logging;
- privacy exclusion counts;
- minimum query frequency settings;
- whether WANDS query rows were loaded into the selected store;
- whether the snapshot was created before the latest catalog or query import.

Privacy-rejected terms should remain excluded. Lowering a threshold must not turn prohibited query text into evidence.

## Candidate cannot be proposed

Common causes are:

- no approved snapshot;
- baseline captured against another store or physical index;
- unsupported native query shape;
- stale index evidence;
- candidate outside the allowed field-boost grammar;
- parent baseline already superseded;
- missing permission.

Recapture the baseline after fixing the cause. Do not edit immutable rows to make identities match.

## Experiment remains processing

Inspect:

- Search Relevance task status;
- bound remote-resource identities;
- queue and cron state;
- OpenSearch logs;
- Magento exception and system logs;
- whether the runtime restarted during processing.

Cron may poll already submitted work, but it cannot approve or resubmit a paid judgment run. Classify an interrupted run explicitly before starting another.

## Experiment is partial, stale, or inconclusive

- `PARTIAL` means effective judged coverage is below the required complete boundary.
- `STALE` means current index evidence differs from the frozen experiment evidence.
- `INCONCLUSIVE` means a guardrail failed or improvement did not reach the configured minimum.
- `EXPLORATORY` means evidence is useful for review but is not eligible for live acceptance.

These are evidence states, not UI errors. Resolve the underlying coverage, index, or quality problem and create new immutable evidence.

## Activation is refused

Activation fails closed when acceptance, identity, store, index, or predecessor checks no longer match.

Verify the accepted experiment and current physical index. If the catalog changed, create a new snapshot, baseline, candidate, judgments, and experiment. Do not update hashes or current-state pointers manually.

## Storefront search appears unchanged

Confirm:

- the selected store and storefront store code;
- an `APPLY` event exists for that store;
- the candidate differs from stock behavior for the tested query;
- the request uses `quick_search_container`;
- caches and long-running workers have been refreshed;
- the Hybrid integration is passing the native lexical candidate through the supported adapter;
- the request is not a GraphQL or custom path intentionally outside the mapper transformation.

Use the exact query and document movement from the accepted experiment. An arbitrary storefront query may not exercise the changed field.

## TLS and Admin two-factor authentication

WebAuthn requires a valid browser-trusted TLS certificate. On the private lab, use Google Authenticator until the certificate chain is corrected. Do not disable two-factor authentication to work around a certificate problem.

## Live-search rollback

Use the Workbench rollback action to append a new event that restores the previous bounded transformation. Verify the storefront result and event chain afterward.

Do not use file rollback, database restore, or module disable as a substitute for the audited live-search rollback unless the application itself is unavailable.

## Package or runtime rollback

Package and OpenSearch runtime rollback are operational changes outside the Workbench event chain.

Before either rollback:

- identify the exact prior package or runtime digest;
- preserve the failed state for diagnosis;
- record affected stores and active runs;
- stop overlapping work;
- apply the tested rollback procedure;
- rerun health and smoke checks;
- confirm that database schema and persisted evidence remain readable.

## Disable, uninstall, and remote resources

Disabling the module does not delete evidence. The verified uninstall path omits `--remove-data` and preserves the thirteen Workbench tables, OpenSearch configuration, and the exact inventoried Search Relevance resources.

The cleanup inventory is preview only. Remote deletion requires a separate exact inventory, approval, and verification. Never infer remote deletion from uninstall, rollback, or package retirement.
