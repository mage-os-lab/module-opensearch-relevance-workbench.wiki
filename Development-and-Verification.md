# Development and Verification

The repository is an incubation package with strict evidence and clean-port boundaries. Development should keep domain behavior deterministic, framework integration thin, and publication states explicit.

## Repository structure

| Path | Responsibility |
| --- | --- |
| `Api/` | Public service contracts and data interfaces |
| `Controller/Adminhtml/` | POST and read-only Admin action boundaries |
| `Model/` | Domain services, persistence, adapters, evaluation, activation, and LLM workflow |
| `Plugin/` | Bounded storefront query application |
| `Block/`, `view/adminhtml/` | Admin workspace rendering and assets |
| `etc/` | Module, ACL, menu, route, dependency injection, cron, and schema configuration |
| `Test/Unit/` | Fast deterministic test catalog |
| `Test/Fixture/` | Runtime and acceptance fixtures |
| `dev/ci/` | OpenSearch, security, installed Mage-OS, lifecycle, and manifest harnesses |
| `docs/` | Deep technical and acceptance records |

## Local quality gates

Install the locked development dependencies, then run:

```bash
composer test:unit
composer lint
composer analyse
composer validate --strict
git diff --check
```

Record the exact failing test or rule. Do not hide unrelated baseline failures, and do not report a focused green test as a green full suite.

## Runtime and security contracts

Run the three OpenSearch lanes against the reviewed runtime:

```bash
dev/ci/run-opensearch-contract.sh
dev/ci/run-opensearch-restart-contract.sh
dev/ci/run-opensearch-security-contract.sh
```

The restricted-role lane is important. A superuser success does not prove the published least-privilege contract.

## Installed Mage-OS verification

Use the repository's installed fixture harness for:

- module enablement and declarative schema;
- Admin routes, ACL, POST enforcement, and form keys;
- Luma, Hyva, and GraphQL behavior;
- Hybrid adapter integration;
- multi-store isolation;
- cron and queue behavior;
- disable, re-enable, and uninstall rehearsal;
- small and selected large-catalog profiles.

Capture the exact Mage-OS commit, PHP version, OpenSearch image ID, plugin versions, module artifact SHA-256, fixture profile, and store scope.

## Phase 2 evidence manifests

The Phase 2 continuation adds a machine-readable manifest validator. A complete private session validates five predecessor records and then their final manifest:

```bash
php dev/ci/validate-phase-two-preregistration.php \
  /private/session/path/phase-2-preregistration.json

php dev/ci/validate-phase-two-authorization.php \
  /private/session/path/phase-2-preregistration.json \
  /private/session/path/phase-2-authorization.json

php dev/ci/validate-phase-two-result.php \
  /private/session/path/phase-2-preregistration.json \
  /private/session/path/phase-2-authorization.json \
  /private/session/path/phase-2-result.json

php dev/ci/validate-phase-two-operations.php \
  /private/session/path/phase-2-preregistration.json \
  /private/session/path/phase-2-authorization.json \
  /private/session/path/phase-2-result.json \
  /private/session/path/phase-2-operations.json

php dev/ci/validate-phase-two-failure.php \
  /private/session/path/phase-2-preregistration.json \
  /private/session/path/phase-2-authorization.json \
  /private/session/path/phase-2-result.json \
  /private/session/path/phase-2-operations.json \
  /private/session/path/phase-2-failure.json

php dev/ci/validate-phase-two-manifest.php \
  /private/session/path/phase-2-preregistration.json \
  /private/session/path/phase-2-authorization.json \
  /private/session/path/phase-2-result.json \
  /private/session/path/phase-2-operations.json \
  /private/session/path/phase-2-failure.json \
  /private/session/path/phase-2-manifest.json
```

The manifest should bind, at minimum:

- module commit and package SHA-256;
- OpenSearch image and plugin identity;
- Java, operating-system, JAR, and base-image evidence;
- provider, model, prompt, and judgment artifacts when applicable;
- security and restart results;
- operations owner and rollback target;
- final decision classification.

Missing evidence should remain missing. Do not substitute a moving tag, local filename, or narrative assertion for an immutable identity.

## Change discipline

For behavioral work:

1. write or update the focused test;
2. make the smallest complete domain change;
3. run the focused test;
4. run the relevant catalog;
5. run static analysis and style gates;
6. exercise the installed or browser path when the change crosses that boundary;
7. update the canonical documentation and roadmap record;
8. inspect the staged diff and preserve unrelated work.

Never make an immutable evidence row mutable to simplify a migration. Add a new record or event and preserve the previous identity.

## Security review points

Every new action should answer:

- which exact ACL resource authorizes it;
- whether it is read-only or requires POST plus form key;
- which store scope it can access;
- whether it can authorize provider spend;
- whether it can change live storefront state;
- whether cron or a queue consumer can invoke it;
- which immutable identity and actor audit it records;
- how it fails when OpenSearch or persisted state is unavailable.

Secrets belong in supported credential stores. Connector credentials remain in OpenSearch ML Commons. Tests, fixtures, logs, documentation, screenshots, and Git history must not contain them.

## Hybrid compatibility review

Keep `AdapterFactory` and `EngineResolver` as the engine integration boundary. A new engine path must provide a reviewed native lexical capture and application contract.

Do not claim Hybrid support if a change modifies or bypasses:

- embeddings;
- encoder identity;
- dense query construction;
- fusion weights;
- final search pipeline;
- generation behavior.

Those are separate product surfaces and require their own proposal, tests, evidence, and acceptance.

## Documentation and Git states

Keep these states separate:

- prepared;
- locally verified;
- committed;
- pushed;
- CI green;
- deployed;
- live verified;
- user accepted.

Update the Wiki for durable operator and reviewer guidance. Keep exact session identities and acceptance artifacts in versioned repository records. A Wiki update does not update the package, and a package push does not deploy the lab.

## Before opening a review

Provide:

- exact commit and artifact hash;
- concise behavioral change;
- test catalogs run and their results;
- installed or browser evidence when applicable;
- known limitations and skipped lanes;
- migration and rollback notes;
- documentation pages affected;
- explicit statement of what has not been pushed, deployed, or accepted.
