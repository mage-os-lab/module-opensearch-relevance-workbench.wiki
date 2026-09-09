# Configuration and Permissions

The human Workbench uses the store's existing Mage-OS OpenSearch connection. Magento configuration is needed only for the private-lab LLM path.

## Configuration location

**Stores > Configuration > Catalog > OpenSearch Relevance Workbench**

The section is global only. It is not configurable separately at website or store scope.

## Private Lab LLM Judgments

| Field | Default | Validation |
| --- | --- | --- |
| Enable reviewed Phase 2 workflow | No | Explicit Yes or No |
| Allowlisted deployed models | Empty | One line per model |
| Frozen rating prompt | Pointwise rating prompt | Must contain query and result placeholders |
| Disclosed product fields | `name,sku` | `name` and optional `sku` only |
| Token limit per request | `1000` | Integer from 1 through 8,192 |
| Connector retry maximum | `0` | Integer from 0 through 3 |
| Interrupted-run deadline | `15` minutes | Integer from 5 through 120 |

Model lines use:

```text
model-id|display name|provider
```

Example with non-secret placeholders:

```text
deployed-model-id|Approved relevance judge|Approved provider
```

Do not place an endpoint, key, token, secret, or connector credential in this field.

The prompt must include one result placeholder and one query placeholder:

- result: `{{hits}}` or `{{results}}`;
- query: `{{queryText}}` or `{{searchText}}`.

Changing the prompt creates a new cache and authorization identity.

## ACL resources

| Admin label | Resource | Allows |
| --- | --- | --- |
| View Status and Results | `MageOS_OpenSearchRelevanceWorkbench::view` | Open Workbench, preflight, histories, polling |
| Preview Query Data | `...::preview_queries` | Read preview of eligible search terms |
| Approve Query Snapshots | `...::approve_snapshots` | Approve exact previews and scheduled drafts |
| Curate Human Ratings | `...::curate_ratings` | Prepare and save ratings, preview and calibrate LLM runs |
| Manage Search Configurations | `...::manage_configurations` | Capture baseline and build candidates |
| Run Offline Experiments | `...::run_experiments` | Run experiments and accept evidence |
| Export Evidence Packages | `...::export_proposals` | Download accepted evidence packages |
| Activate and Roll Back Live Configuration | `...::apply_live_configuration` | Change or restore storefront Workbench state |
| Authorize Paid Judgments | `...::authorize_paid_judgments` | Submit one exact confirmed LLM envelope |
| Manage Workbench Settings | `...::manage_settings` | Configuration and snapshot schedules |
| Preview Owned Remote Resources | `...::cleanup_remote_resources` | Exact-identity inventory only |

All state-changing Admin controllers use POST and Magento form-key validation.

## Recommended roles

### Read-only reviewer

Grant only `View Status and Results`.

This role can inspect current state, evidence, and history but cannot prepare or change anything.

### Human relevance evaluator

Grant:

- view;
- preview queries;
- approve snapshots when the evaluator owns that decision;
- curate ratings;
- manage configurations;
- run experiments;
- export evidence;
- manage settings only if schedules are in scope;
- cleanup preview.

Do not grant activation or paid authorization for an observation-only pilot.

### Activation operator

Grant the human workflow permissions plus `Activate and Roll Back Live Configuration` only to the person accountable for the exact storefront change.

### LLM cost operator

Grant `Authorize Paid Judgments` only to the person accountable for the exact envelope and spend ceiling. This permission does not imply activation authority.

### Restricted merchant pilot

The prepared Phase 3 access profile grants the human workflow but excludes both:

- `apply_live_configuration`;
- `authorize_paid_judgments`.

The participant must not receive unrestricted `All` access or permission to edit roles.

## Cron jobs

| Job | Schedule | Allowed behavior |
| --- | --- | --- |
| `osrw_prepare_snapshot_drafts` | Every 15 minutes | Prepare due local drafts |
| `osrw_poll_llm_judgments` | Every 5 minutes | Poll already submitted remote runs |

Cron cannot approve snapshots, authorize or submit LLM work, save human ratings, run experiments, accept evidence, export proposals, activate, roll back, or delete remote resources.

## Security rules

- Keep provider credentials in ML Commons.
- Use exact deployed model IDs, not a free-form endpoint.
- Keep representative query and product context out of debug logs.
- Give the Workbench principal only the tested Search Relevance actions.
- Do not grant direct catalog-document or cluster-settings read access.
- Keep activation and paid authorization on different resources.
- Review role inheritance after every Magento role change.
- Verify permissions using the exact participant account before a pilot.

## Configuration changes create new evidence identities

A change to model, prompt, disclosed fields, token limit, retry limit, timeout, connector, OpenSearch runtime, or module code invalidates old LLM authorization assumptions. Preview again and create new evidence instead of relabeling old work.
