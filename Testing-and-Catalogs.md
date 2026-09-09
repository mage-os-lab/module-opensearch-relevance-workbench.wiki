# Testing and Catalogs

The test catalog is deliberately layered. Fast deterministic tests prove domain rules. Installed Mage-OS lanes prove framework integration. Larger catalogs exercise the same workflow against more realistic search demand and product diversity.

No generated catalog, deterministic judgment, or synthetic query set proves merchant relevance, conversion, revenue, provider capacity, or production readiness.

## Current catalog size

The published source has 287 unit tests and 1,387 assertions. The additional runtime counts below are historical, lane-specific checkpoints; use the [current CI results](https://github.com/mage-os-lab/module-opensearch-relevance-workbench/actions) for the reviewed commit:

| Catalog | Tests | Assertions | Purpose |
| --- | ---: | ---: | --- |
| Unit catalog | 287 | 1,387 | Domain rules, persistence, controllers, adapters, permissions, lifecycle, and failure handling |
| OpenSearch runtime contract | 4 | 89 | Search Relevance API routes and owned-resource behavior |
| Restart and persistence | 1 | 17 | Runtime state survives a restart |
| Restricted-role security | 4 | 28 | Least-privilege route matrix and explicit denials |

Installed Mage-OS, Hyva, Luma, GraphQL, multi-store, lifecycle, uninstall, and catalog-size lanes add system-level coverage around those counts.

## Deterministic OpenSearch catalog

The fast runtime fixture uses eight catalog documents with IDs `910001` through `910008`. It covers:

- lexical queries such as `boots`, `red dress`, and `winter coat`;
- a known-item SKU query, `MUG-001`;
- Unicode input through `café table`;
- category and attribute variation;
- seven source query rows, six safe terms after privacy filtering;
- one email-shaped term that must be excluded;
- replacement behavior that deletes one stale document and leaves seven current documents.

This fixture is intentionally small. Its value is determinism, exact expected results, and quick diagnosis.

## Small installed Mage-OS catalog

The standard private-lab fixture contains:

| Item | Count |
| --- | ---: |
| Magento product entities | 1,200 |
| Indexed searchable documents at the recorded checkpoint | 816 |
| Query terms | 100 |
| Baseline configurations | 5 |
| Candidate configurations | 5 |
| Baseline and candidate pairs | 50 |

This lane is useful for repeatable end-to-end work, Admin workflow checks, and storefront verification without the cost of a large catalog.

## WANDS catalog

The larger private-lab catalog is based on the WANDS product-search dataset. At the recorded 2026-09-01 checkpoint it contained:

| Item | Count |
| --- | ---: |
| Magento product entities across the installation | 44,194 |
| WANDS documents in store 2 | 42,994 |
| Search-query rows for store 2 | 481 |
| Existing documents in store 1 | 816 |

The recorded checkpoint did not yet have Hybrid generation active for the WANDS store. Verify current generation and consumer state before treating new Hybrid evidence as representative. The checkpoint is historical evidence, not a claim about the current server state.

The WANDS lane is appropriate for:

- broad product-title and description diversity;
- longer result sets;
- realistic query and product vocabulary;
- store isolation checks;
- evidence movement review;
- detecting assumptions that only hold for the small fixture.

## Generated scale profiles

The repository also defines deterministic catalog-size profiles:

| Profile | Simple products | Configurable products | Variations per configurable | Categories |
| --- | ---: | ---: | ---: | ---: |
| Small | 800 | 16 | 24 | 30 |
| Medium | 24,000 | 640 | 24 | 300 |
| Large | 300,000 | 8,000 | 24 | 3,000 |
| Extra large | 600,000 | 16,000 | 24 | 6,000 |

These profiles test scale mechanics. They are not substitutes for real merchant query logs, catalog semantics, merchandising rules, or business outcomes.

## Coverage by surface

### Storefront and API

- Luma quick search
- Hyva quick search
- GraphQL search requests
- stock Mage-OS OpenSearch
- the native lexical candidate stage of Mage-OS OpenSearch Hybrid

### Administrative workflow

- read-only readiness and store focus;
- query preview and approval;
- baseline capture and candidate creation;
- human and deterministic LLM judgments;
- evidence calculation and acceptance;
- activation and audited rollback;
- remote-resource inventory preview.

### Isolation and lifecycle

- store-scoped snapshots, configurations, experiments, and live state;
- a fresh secondary store remaining empty while all-store status can see both stores;
- module disable and re-enable;
- uninstall without data removal;
- preservation of database and remote-resource evidence.

## Running the main catalogs

From the module repository:

```bash
composer install
composer test:unit
composer lint
composer analyse
composer validate --strict
```

Run the public OpenSearch integration and security contracts:

```bash
composer fixture:up
composer test:integration
composer fixture:down

composer fixture:security:up
composer test:security
composer fixture:security:down
```

Run installed Mage-OS acceptance through the repository harness:

```bash
composer fixture:mageos:up
MAGEOS_PHP_BINARY=/opt/homebrew/opt/php@8.4/bin/php dev/ci/run.sh
composer fixture:mageos:down
```

Run the wired larger-catalog lane in a new disposable fixture:

```bash
composer fixture:mageos:up
MAGEOS_FIXTURE_ROOT=/private/tmp/osrw-mageos-large-catalog \
MAGEOS_PHP_BINARY=/opt/homebrew/opt/php@8.4/bin/php \
dev/ci/run-large-catalog.sh
composer fixture:mageos:down
```

Only the derived small profile is wired into this repository. Record the exact profile, store, physical index, document count, runtime image, module artifact, and elapsed time with the result. Never point the runner at an existing or valuable Magento installation.

## Interpreting a green run

A green run proves only the lane it executed.

- Unit success does not prove installation or browser behavior.
- OpenSearch contract success does not prove Magento integration.
- Installed success on 1,200 products does not prove large-catalog capacity.
- Large-catalog completion does not prove relevance quality.
- Deterministic LLM evidence does not prove an external provider path.
- Offline metric improvement does not prove a commercial outcome.

Use the smallest catalog that can answer the current question, then move to the next lane only when the earlier boundary is understood.
