# Getting Started

The Workbench is an experimental package maintained in Mage-OS Lab. Install it only in a private development, disposable qualification, or explicitly approved review environment.

## Requirements

| Requirement | Target or qualification boundary |
| --- | --- |
| PHP | 8.3, 8.4, or 8.5 |
| Mage-OS | 3.5.x |
| Search service | OpenSearch 3.8.0 |
| Human experiments | Search Relevance Workbench 3.8.0.0 |
| LLM judgments | ML Commons 3.8.0.0 plus the explicitly reviewed runtime candidate |
| Hybrid search | Optional `MageOS_OpenSearchHybrid` integration |
| Frontend | Luma, Hyva, and GraphQL baseline paths are covered |

Mage-OS 3.5.x is the documentation target. Check the published [Composer constraints](https://github.com/mage-os-lab/module-opensearch-relevance-workbench/blob/main/composer.json) and [installation qualification](https://github.com/mage-os-lab/module-opensearch-relevance-workbench/blob/main/docs/INSTALLATION.md) before installing; this version label alone does not establish dependency compatibility or installed qualification on 3.5.x.

The module name is `MageOS_OpenSearchRelevanceWorkbench`. The Composer package name is `mage-os/module-opensearch-relevance-workbench`.

## License and support boundary

The package declares `OSL-3.0` and `AFL-3.0`. The complete terms are in `LICENSE.txt` and `LICENSE_AFL.txt` in the source repository.

The Workbench is currently an incubation package. The dependency-corrected OpenSearch LLM runtime is a review candidate, not an official OpenSearch distribution or a production-supported artifact. Passing private-lab tests does not create a support commitment for that runtime.

## Before installation

Record these items before changing an environment:

- exact module commit or package SHA-256;
- exact OpenSearch image ID or registry digest;
- environment and store views in scope;
- current search engine and current live Workbench state;
- Magento database backup;
- OpenSearch configuration and runtime rollback target;
- deployment operator and operations owner;
- whether Hybrid consumers or catalog generation are active.

Do not identify the reviewed runtime by a mutable Docker tag alone.

## Install from the Mage-OS Lab repository

The module is at the repository root. Composer can discover `mage-os/module-opensearch-relevance-workbench` directly from the public VCS repository without a subdirectory or private repository credentials.

From the Mage-OS project root:

```bash
composer config repositories.osrw vcs https://github.com/mage-os-lab/module-opensearch-relevance-workbench
composer require 'mage-os/module-opensearch-relevance-workbench:dev-main'
php bin/magento module:enable MageOS_OpenSearchRelevanceWorkbench
php bin/magento setup:upgrade
php bin/magento setup:di:compile
php bin/magento setup:static-content:deploy -f en_US --area adminhtml --theme Magento/backend
php bin/magento cache:clean config layout block_html full_page
```

`dev-main` follows ongoing development. Retain the generated `composer.lock`, review the exact resolved source commit before using a shared environment, and check the dependency constraints linked above. No tagged 1.0 release is implied.

For an `app/code` review installation, place the module at:

```text
app/code/MageOS/OpenSearchRelevanceWorkbench
```

Run the same Magento upgrade, compilation, static-content, and cache commands afterward.

## Verify the installation

```bash
php bin/magento maintenance:status
php bin/magento module:status \
  MageOS_OpenSearchRelevanceWorkbench \
  MageOS_OpenSearchHybrid
php bin/magento setup:db:status
php bin/magento indexer:status catalogsearch_fulltext
php bin/magento config:show catalog/search/engine
```

Expected results:

- maintenance mode is disabled;
- the Workbench is enabled;
- the Hybrid module is enabled only when that engine is intended;
- declarative schema is current;
- `catalogsearch_fulltext` is ready;
- the configured engine is the engine the operator expects.

## Open the Admin workspace

Sign in to Magento Admin and open:

**Marketing > OpenSearch Relevance Workbench**

The user needs `View Status and Results` to open the page. Additional actions require separate permissions described in [Configuration and Permissions](Configuration-and-Permissions).

## First-session sequence

1. Select the intended store through **Catalog focus**.
2. Run **Read-only preflight**.
3. Confirm the engine, OpenSearch version, evaluation scope, and readiness indicators.
4. Confirm the current storefront state shown in the command header.
5. Preview query data for the intended date window.
6. Inspect excluded and privacy-rejected terms before approving anything.
7. Stop if the store, physical index, document count, or evaluation scope is unexpected.

Changing Catalog focus does not change live search. It only filters the current administrator's workspace and preselects a store for new work.

## OpenSearch preparation

The Workbench uses the store-configured Mage-OS OpenSearch client. It does not introduce another endpoint or credential store.

For the human workflow, the Workbench principal needs the tested Search Relevance routes for owned query sets, configurations, judgments, and experiments. For the private LLM workflow, create connectors and deploy models in ML Commons outside Magento. Add only model identifiers and display metadata to Magento.

Use the least-privilege role covered by the security catalog. Do not grant direct catalog-document or cluster-settings reads merely to make setup easier.

## Updating

Treat any module, OpenSearch, Search Relevance, ML Commons, prompt, model, connector, JAR, or base-image change as a new qualification identity.

Before updating:

1. stop new paid authorizations;
2. let active runs finish or classify them as interrupted;
3. retain the current module and runtime as rollback targets;
4. back up all thirteen Workbench tables and OpenSearch operational configuration;
5. run the complete automated and installed qualification catalogs;
6. compare permissions, dependencies, licenses, and configuration;
7. obtain acceptance for the new exact artifact.

## Disable and uninstall

Disabling or uninstalling the module does not mean its database records or remote OpenSearch resources should be deleted.

The verified uninstall rehearsal removes the package without `--remove-data`, recompiles Mage-OS, and retains all thirteen Workbench tables, the exact inventoried remote resources, and `catalog/search/*` configuration. Remote deletion remains a separate, explicit operation with its own inventory and approval.

See [Operations and Troubleshooting](Operations-and-Troubleshooting) before disabling, uninstalling, or retiring a runtime.
