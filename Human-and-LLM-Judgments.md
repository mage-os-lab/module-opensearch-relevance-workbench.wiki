# Human and LLM Judgments

Human review is the reference and override authority in the Workbench. LLM ratings can reduce repetitive work, but they cannot become decision evidence until they pass a representative human calibration gate.

## Human judgment

The normal human queue uses five queries at depth ten. The calibration queue uses twenty queries.

For each query and product pair, the reviewer sees product name, SKU, baseline rank, and candidate rank, then selects:

- `0`: not relevant;
- `0.5`: partially relevant;
- `1`: relevant.

The saved set is immutable and binds the rating to:

- query hash;
- document ID;
- approved snapshot;
- frozen index evidence;
- reviewer Admin user;
- rating time.

All displayed pairs must be completed. A partial form or changed identity is rejected.

## Independent calibration order

Complete and freeze the human reference before the reviewer sees provider ratings. This reduces anchoring and preserves the human set as an independent standard.

Preregister at least:

- twenty reviewed queries;
- one hundred query-product pairs;
- one known-item query and expected item;
- the human reviewer;
- a quadratic weighted kappa floor of `0.60`;
- the exact store, snapshot, baseline, candidate, and index evidence.

## Private-lab configuration

The settings are under:

**Stores > Configuration > Catalog > OpenSearch Relevance Workbench > Private Lab LLM Judgments**

| Setting | Default | Allowed boundary |
| --- | --- | --- |
| Enabled | No | Private reviewed workflow only |
| Models | Empty | One `model-id|display name|provider` per line |
| Prompt | Pointwise 0, 0.5, 1 prompt | Must contain a query and result placeholder |
| Context fields | `name,sku` | `name` plus optional `sku` only |
| Token limit | `1000` | 1 through 8,192 |
| Maximum retries | `0` | 0 through 3 |
| Processing deadline | `15` minutes | 5 through 120 minutes |

Magento stores model identifiers and display metadata, not connector endpoints or credentials.

## Preview envelope

Preview is read only. It runs bounded baseline and candidate searches, materializes only approved product context, and freezes:

- model ID, display name, and provider;
- prompt text and SHA-256;
- disclosed fields;
- query count and result depth;
- token limit and request-size bound;
- retry limit and maximum calls;
- optional currency-denominated spend ceiling;
- cache policy and identity;
- snapshot, baseline, candidate, and index evidence;
- complete envelope SHA-256.

Inspect the entire envelope before authorizing anything. A changed input produces a different envelope and requires a new preview.

The envelope records token, call, retry, and optional spend estimates. These values do not enforce provider spending caps or configure OpenSearch connector retries. Use the [current LLM operations guide](https://github.com/mage-os-lab/module-opensearch-relevance-workbench/blob/main/docs/LLM-OPERATIONS.md) for those boundaries.

## Separate authorization

Submission is a separate POST action protected by `Authorize Paid Judgments`.

The administrator must confirm the exact preview hash within five minutes. The authorization records the administrator, confirmed hash, numeric bounds, spend ceiling, authorization time, and expiry.

Calls already accepted by OpenSearch cannot be reliably cancelled. Disabling the Magento setting prevents new work but does not guarantee cancellation of an in-flight remote task.

## Provider boundary

OpenSearch ML Commons owns:

- provider connector and endpoint;
- provider credentials;
- deployed model;
- transport, retry, and read-timeout enforcement.

The Workbench creates the exact owned query set and two search configurations, submits one bounded judgment, stores the remote identity, and polls its state.

Magento's storefront request suppresses source fields because normal storefront search needs product IDs. Remote LLM materialization removes only that suppression so Search Relevance can assemble the fields approved in the envelope. The connector still receives only those approved fields.

## State model

| State | Meaning | Decision eligible |
| --- | --- | --- |
| `SUBMISSION_UNKNOWN` | Original submission outcome needs read-only identity recovery | No |
| `REMOTE_PROCESSING` | Remote work is active before the deadline | No |
| `INTERRUPTED` | Work remained processing after its deadline | No |
| `FAILED` | Terminal failure or invalid terminal rating contract | No |
| `PARTIAL` | Missing, failed, or unrated expected items | No |
| `AWAITING_CALIBRATION` | Complete provider result, human gate not yet applied | No |
| `EXPLORATORY` | Calibration ran but one or more floors failed | No |
| `CALIBRATED` | Representative human gate passed | Yes, through the effective judgment |

Before paid creation, the module persists a submission claim and disables transport retries. An uncertain run stays blocked from resubmission. Use its **Refresh** action for read-only recovery of one exact matching remote identity; missing or ambiguous matches remain blocked. Cron polls bound runs only. Polling cannot overwrite a terminal calibration state.

## Restart behavior

Search Relevance 3.8 runs LLM judgment work in memory after persisting `PROCESSING`. OpenSearch restart kills that task and does not resume it.

The Workbench therefore:

- keeps the run processing before the deadline;
- records it as `INTERRUPTED` after the deadline;
- never fabricates a terminal result;
- never automatically resubmits;
- requires a new preview and authorization for another run.

## Calibration and overrides

Calibration requires the same store, snapshot, physical index, and index-evidence identity as the human reference.

The registered gate requires:

- at least 20 queries;
- at least 100 overlapping query-product pairs;
- quadratic weighted kappa of at least `0.60`;
- no gross failure on the preregistered known item.

Every disagreement remains visible. A human override is a new immutable record for an exact query-document pair. The effective judgment uses the human value wherever an override exists and the provider value elsewhere.

Only the effective calibrated judgment can be used by an experiment that might become a winner.

## Privacy and logging

Treat raw search terms, product context, prompts, responses, disagreements, and remote resource IDs as sensitive operational data.

Do not:

- enable connector or ML Commons debug payload logging with representative data;
- store provider keys in Magento;
- put credentials in evidence JSON;
- commit private query text;
- retain unrestricted screenshots of sensitive queries;
- reuse provider output as the human-before-LLM reference.

Evidence exports exclude approved query text. OpenSearch and provider retention require their own review.

## Machine-checkable Phase 2 evidence chain

The private session can be validated as six linked records:

1. preregistration;
2. authorization;
3. provider result and calibration;
4. operations rehearsal;
5. deterministic failure-state evidence;
6. final manifest.

Each validator rejects undeclared fields such as `api_key`, outputs canonical hashes and reason codes, and never authorizes provider calls, deployment, live-search mutation, deletion, or Phase 2 completion.

See [Development and Verification](Development-and-Verification) for the commands.
