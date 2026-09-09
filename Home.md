# OpenSearch Relevance Workbench for Mage-OS

OpenSearch Relevance Workbench gives a Mage-OS search operator a controlled way to capture current catalog-search behavior, test one bounded relevance change, judge the exact results, and decide whether that change should reach storefront search.

The Workbench runs inside Magento Admin. It supports stock Mage-OS OpenSearch and the native lexical candidate stage of Mage-OS OpenSearch Hybrid. It keeps query snapshots, catalog-index evidence, configurations, judgments, experiments, activation events, and rollback state tied to immutable identities.

## Current status

The application is available for Mage-OS Lab review. It is not production qualified.

| Area | Current state |
| --- | --- |
| Human workflow | Implemented and verified through activation and rollback |
| Hybrid integration | Installed and verified for the native lexical candidate stage |
| Bounded LLM workflow | Implemented and verified with deterministic private-lab evidence |
| LLM runtime | `REVIEW_CANDIDATE`, not an official or production-supported OpenSearch distribution |
| Merchant calibration | Open |
| Provider-backed acceptance | Open |
| Production use | Not authorized |

The present automated catalog contains 287 unit tests with 1,387 assertions. Separate runtime, restart, security, installed Mage-OS, Hyva, multi-store, lifecycle, uninstall, and catalog-size lanes cover the surrounding system contracts. See [Testing and Catalogs](Testing-and-Catalogs).

## The operator workflow

The Admin page presents six steps:

1. **Readiness** checks the configured search engine, OpenSearch capabilities, and blockers.
2. **Snapshot** previews Magento search demand and approves one immutable query set.
3. **Tune** captures the native Mage-OS request and builds one bounded field-boost candidate.
4. **Judge** collects human ratings or runs a separately authorized, bounded LLM judgment.
5. **Compare** computes offline evidence, shows regressions, and requires explicit acceptance.
6. **Activate** rechecks the exact catalog index, applies the accepted candidate, and retains rollback.

Start with [Merchant Workflow](Merchant-Workflow) if you are reviewing search quality. Start with [Getting Started](Getting-Started) if you are installing the module. Developers should begin with [Architecture and Data Model](Architecture-and-Data-Model).

## What the Workbench can change

Version 1 can apply one transformation: bounded boosts to fields already present in the captured native query.

It cannot add arbitrary query JSON, scripts, pipelines, indexes, mappings, filters, or aliases. When Hybrid is active, the Workbench changes only the contract-defined lexical candidate input. It does not change the encoder, embeddings, dense query, fusion weights, generation, or final search pipeline.

## Safety model

The product separates evaluation, acceptance, activation, provider authorization, rollback, and deletion into different boundaries.

- Previewing an LLM envelope does not authorize provider calls.
- Accepting offline evidence does not change storefront search.
- Activating a candidate requires a fresh exact index-evidence check.
- Rollback appends a new event instead of editing history.
- Cron can prepare drafts and poll submitted runs, but cannot approve, authorize, spend, accept, activate, roll back, or delete.
- Remote-resource cleanup is preview only.
- Connector credentials remain in OpenSearch ML Commons and never enter Magento configuration.

Generated catalogs and deterministic judgments prove mechanics. They do not prove merchant relevance, conversion, revenue, capacity, or production readiness.

## Documentation map

- [Getting Started](Getting-Started)
- [Merchant Workflow](Merchant-Workflow)
- [Hybrid Search Integration](Hybrid-Search-Integration)
- [Human and LLM Judgments](Human-and-LLM-Judgments)
- [Evidence, Activation, and Rollback](Evidence-Activation-and-Rollback)
- [Configuration and Permissions](Configuration-and-Permissions)
- [Architecture and Data Model](Architecture-and-Data-Model)
- [Testing and Catalogs](Testing-and-Catalogs)
- [Private Lab Review Guide](Private-Lab-Review-Guide)
- [Operations and Troubleshooting](Operations-and-Troubleshooting)
- [Development and Verification](Development-and-Verification)
- [Current Status and Roadmap](Current-Status-and-Roadmap)

## Source of truth

This Wiki provides operator and reviewer guidance for the [Mage-OS Lab repository](https://github.com/mage-os-lab/module-opensearch-relevance-workbench). The maintained source documentation and the exact artifact under review take precedence over historical lab checkpoints in these pages.

- [README](https://github.com/mage-os-lab/module-opensearch-relevance-workbench/blob/main/README.md)
- [Installation and recovery](https://github.com/mage-os-lab/module-opensearch-relevance-workbench/blob/main/docs/INSTALLATION.md)
- [How it works](https://github.com/mage-os-lab/module-opensearch-relevance-workbench/blob/main/docs/HOW-IT-WORKS.md)
- [LLM operations](https://github.com/mage-os-lab/module-opensearch-relevance-workbench/blob/main/docs/LLM-OPERATIONS.md)
- [Guided merchant reviews](https://github.com/mage-os-lab/module-opensearch-relevance-workbench/blob/main/docs/MERCHANT-WORKFLOW.md)
- [Development conventions](https://github.com/mage-os-lab/module-opensearch-relevance-workbench/blob/main/docs/DEVELOPMENT.md)
- [Test catalogs](https://github.com/mage-os-lab/module-opensearch-relevance-workbench/blob/main/docs/TEST-CATALOGS.md)
- [Release notes](https://github.com/mage-os-lab/module-opensearch-relevance-workbench/blob/main/CHANGELOG.md)
