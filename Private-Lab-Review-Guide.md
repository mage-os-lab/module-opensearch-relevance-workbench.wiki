# Private Lab Review Guide

The private review environment is intended for hands-on product and workflow review. It is not a production environment and should not be used as evidence that the package is ready for a merchant rollout.

## Review location

Use your own approved development or review store. Sign in through its normal Magento Admin URL, then open **Marketing > Search Performance** for guided reviews or **Marketing > OpenSearch Relevance Workbench** for advanced evaluation.

Ask the environment owner for access through the normal private channel. Keep Admin URLs, credentials, one-time codes, and private backup paths out of the public Wiki, issues, screenshots, and test records. Use the store's configured two-factor authentication and a trusted TLS certificate.

## Review identity

Record the exact [Mage-OS Lab source commit](https://github.com/mage-os-lab/module-opensearch-relevance-workbench/commits/main), installed package hash, deployment artifact hash, and rollback archive hash in the private review record. Record the backup location with the environment owner.

The former repository's dated deployment identities are private historical evidence and are not an installation target for this public copy. Confirm the current module, runtime, catalog, and rollback identities before each session.

## Before creating evidence

1. Confirm the Workbench and Hybrid modules are enabled.
2. Confirm maintenance mode is disabled.
3. Confirm the configured search engine is the intended Hybrid engine.
4. Confirm relevant message queues are empty or intentionally active.
5. Select the WANDS store through **Catalog focus**.
6. Run **Read-only preflight**.
7. Record the physical index, document count, and evaluation scope shown by the UI.
8. Verify that Hybrid product generation is complete for the selected store.

Do not reuse an older snapshot merely because it belongs to the same logical store. A changed physical index or document count requires fresh evidence.

## Recommended review sequence

### 1. Read-only orientation

- Inspect the command header, current storefront state, and readiness panel.
- Change Catalog focus between the WANDS store and the smaller store.
- Confirm that the selected store's records remain isolated.
- Inspect disabled actions and read the reason shown for each blocker.

This step should not create records or change storefront search.

### 2. Query snapshot

- Preview a bounded date range.
- Inspect accepted, excluded, and privacy-rejected terms.
- Confirm that email-shaped or otherwise disallowed terms do not enter the snapshot.
- Approve a fresh immutable snapshot for the WANDS store.

### 3. Baseline and candidate

- Capture the stock native request for the approved snapshot.
- Create one field-boost candidate.
- Keep the candidate small enough that result movement is understandable.
- Confirm that the page shows the exact parent baseline and candidate identity.

For Hybrid, remember that the candidate changes only the native lexical stage. It does not tune embeddings, fusion, generation, or the final pipeline.

### 4. Judgment

- Use human judgments for product-quality review.
- Use deterministic local LLM evidence only for workflow mechanics.
- Do not authorize a paid or external provider run without a separate exact decision covering the provider, model, prompt, query count, token ceiling, and cost ceiling.

Judge query and product usefulness, not just whether a product moved upward.

### 5. Evidence

- Compare NDCG@10, coverage, and known-item guardrails.
- Inspect moved, added, and dropped products.
- Review every known-item regression.
- Confirm that the experiment is not stale, partial, or exploratory before accepting it.

### 6. Activation and rollback

Activation changes live storefront search for the selected store. Use it only when the exact candidate and accepted experiment are understood.

- Recheck the store and current physical index.
- Apply the accepted candidate.
- Verify a known query through the storefront. GraphQL baseline evaluation is separate from storefront activation.
- Roll back once.
- Verify that the prior state is restored and both events remain visible.

## Visual review

Review at desktop width and at a narrow mobile viewport around 390 pixels. Check:

- clear step hierarchy;
- no clipped actions or evidence tables;
- readable disabled-action reasons;
- keyboard focus and labels;
- store and live-state context staying visible;
- loading, empty, error, stale, and success states;
- no unexpected browser console errors.

## Feedback record

For each finding, capture:

- exact page and workflow step;
- selected store;
- snapshot, candidate, experiment, or activation identity;
- expected result;
- observed result;
- screenshot when the problem is visual;
- browser and viewport;
- whether the finding blocks acceptance or is an improvement.

Do not include credentials, one-time codes, approved query text, customer information, or provider secrets.

## What this review can establish

The lab can establish whether the workflow is understandable, bounded, reproducible, auditable, and technically integrated with the current catalog and Hybrid engine.

It cannot establish merchant calibration, provider economics, sustained production capacity, business impact, or production authorization. Those remain explicit later gates in [Current Status and Roadmap](Current-Status-and-Roadmap).
