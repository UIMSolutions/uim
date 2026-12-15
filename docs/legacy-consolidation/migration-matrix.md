# UIM Legacy Consolidation — Phase 1

Status: proposed migration plan, 2026-12-15. No production code moved. All dispositions require review before extraction.

## Scope and reproducible baselines

Recursive Git trees were inspected at these commits; no tree was truncated. Counts include test files and package declarations, not just implementations.

| Repository | Commit | Tree entries | D files |
|---|---|---:|---:|
| uim | [62ca6be30b0e](https://github.com/UIMSolutions/uim/commit/62ca6be30b0e44ec542df46ab64c1aba9af0189f) | 2861 | 1655 |
| uim-foundation | [6d24cc095cf6](https://github.com/UIMSolutions/uim-foundation/commit/6d24cc095cf6383974758a9fd057d6f02b648433) | 31 | 7 |
| uim-framework | [17f367de7604](https://github.com/UIMSolutions/uim-framework/commit/17f367de7604be61e919a3eaa17935577b0acf6b) | 2066 | 1391 |
| uim-developer | [a9a9e4588476](https://github.com/UIMSolutions/uim-developer/commit/a9a9e4588476111c7a54b5b102a0ddc96b1a50ad) | 20 | 5 |
| neko-platform | [4b682e9a6bcb](https://github.com/UIMSolutions/neko-platform/commit/4b682e9a6bcb014372c120d6a7d170ad1bc44209) | 599 | 279 |
| vibe-odata | [96da3a708598](https://github.com/UIMSolutions/vibe-odata/commit/96da3a7085988bc07d508ce83a825b031e20f170) | 31 | 12 |
| vibe-webview | [312ebc5f6ad6](https://github.com/UIMSolutions/vibe-webview/commit/312ebc5f6ad694b5f5a700ab18a83c342596b945) | 195 | 41 |

Compared every legacy D blob SHA against every D blob SHA in the six successors: zero exact matches. This does **not** establish absence of semantic duplicates or prove a newer implementation is better. Package names and target README/DUB architecture were compared; selected legacy manifests were read. Full semantic/API review, complete dependency graph, consumer inventory, licensing per file, CI execution and security review remain open. No build was run. Target paths below are conceptual package ownership, not a claim that packages already exist.

## Architecture rules

Foundation depends only on D/Phobos by default; no vibe.d, Framework or Neko. Framework owns application ports and adapters; Developer owns build-time tooling; Neko owns platform-specific orchestration. vibe-odata owns OData protocol functionality and vibe-webview desktop hosting. Applications remain independently deployable; local event contracts do not imply distributed event delivery. Prefer composition, explicit contracts and typed errors. Preserve Apache-2.0 notices and source commit/path; review exceptions. Never copy a whole legacy package without a dependency and behavior review.

## Migration matrix

MERGE = compare with successor and consolidate; REFACTOR = extract only useful behavior after redesign; REPLACE = prefer existing standard/upstream implementation; ARCHIVE = no active migration planned; MIGRATE = unchanged transfer after verification (none approved at this stage). Wave 1 highest priority, 5 archive review. ARCHIVE is not permission to delete.

| Legacy package | D files | Disposition | Proposed owner | Wave | Gate / action |
|---|---:|---|---|---:|---|
| `baselevel/core` | 75 | MERGE | Foundation/core + Framework/core | 1 | Extract portable functions; compare existing APIs; remove vibe dependency |
| `baselevel/oop` | 136 | MERGE | Foundation/oop + Framework/oop | 2 | Compare patterns and UDAs; avoid universal base classes |
| `baselevel/phobos` | 1 | REPLACE | Phobos | 1 | Retain only demonstrated gaps |
| `baselevel/vibe` | 3 | REPLACE | vibe.d + Framework/web | 2 | Use upstream APIs |
| `lowlevel/caches` | 31 | REFACTOR | Foundation/cache | 2 | Bounded cache, expiration, concurrency tests |
| `lowlevel/commands` | 53 | MERGE | Developer/cli | 3 | Use existing registry; extract help/completion only |
| `lowlevel/consoles` | 75 | MERGE | Developer/cli | 3 | Separate terminal rendering from command execution |
| `lowlevel/containers` | 20 | MERGE | Foundation/collections | 1 | Compare Framework/core and Phobos |
| `lowlevel/errors` | 89 | MERGE | Foundation/errors + Framework/errors | 1 | Neutral errors; HTTP rendering stays Framework |
| `lowlevel/events` | 27 | REFACTOR | Foundation/events | 2 | Local events only; broker adapters separate |
| `lowlevel/i18n` | 66 | MERGE | Foundation/i18n + Framework/i18n | 2 | Pure locale types vs connectors |
| `lowlevel/languages` | 11 | REFACTOR | Developer/languages | 4 | Review language tooling; locale data belongs i18n |
| `lowlevel/logging` | 53 | REFACTOR | Foundation/logging | 2 | Remove console dependency; structured sinks |
| `lowlevel/scriptings` | 9 | REFACTOR | Developer/automation | 4 | Explicit execution permissions; no automatic shell execution |
| `lowlevel/securities` | 9 | REPLACE | Framework/security | 4 | Use maintained security primitives; no legacy crypto by default |
| `infralevel/databases` | 58 | MERGE | Framework/service | 3 | Compare database adapters and transaction boundaries |
| `infralevel/datasources` | 80 | MERGE | Framework/service | 3 | Review ports and adapters; avoid redundant CRUD |
| `infralevel/entitybases` | 12 | MERGE | Framework/emf + service | 3 | Entity metadata; no mandatory base class |
| `infralevel/filesystems` | 71 | REFACTOR | Foundation/io + Framework adapters | 2 | Portable paths; traversal and symlink tests |
| `infralevel/http` | 51 | REPLACE | vibe.d + Framework/web | 3 | Retain only missing tested helpers |
| `infralevel/jsonbases` | 44 | MERGE | Framework/jsons + service | 3 | Separate JSON formats from persistence |
| `infralevel/networks` | 10 | REPLACE | Phobos/vibe.d | 4 | Use upstream network implementations |
| `infralevel/orm` | 47 | MERGE | Framework/service | 3 | Repository ports and mapping; transactions |
| `infralevel/routings` | 41 | REPLACE | vibe.d + Framework/web | 3 | Compare route semantics |
| `infralevel/servers` | 1 | ARCHIVE | None | 5 | Single D file; no migration without demonstrated behavior |
| `infralevel/storage` | 1 | ARCHIVE | None | 5 | Single D file; evaluate against service storage needs |
| `infralevel/validations` | 22 | REFACTOR | Foundation/validation | 2 | Pure rules, typed errors, boundary tests |
| `infralevel/virtualization` | 1 | ARCHIVE | None | 5 | Single D file; Neko provider interfaces preferred |
| `platformlevel/ai` | 12 | ARCHIVE | None | 5 | Reassess only against concrete Neko AI requirements |
| `platformlevel/apps` | 31 | MERGE | Framework/service + Neko Platform | 4 | Separate general lifecycle contracts from platform orchestration |
| `platformlevel/controllers` | 37 | MERGE | Framework/service + web | 3 | Thin controllers and application ports |
| `platformlevel/css` | 26 | MERGE | Framework/web | 4 | Compare Tabler integration; avoid duplicate CSS engine |
| `platformlevel/forms` | 12 | MERGE | Framework/web | 4 | Validation, escaping, accessibility |
| `platformlevel/genetics` | 11 | ARCHIVE | None | 5 | No current product requirement |
| `platformlevel/gui` | 9 | REPLACE | vibe-webview | 4 | Review native desktop gaps only |
| `platformlevel/html` | 179 | MERGE | Framework/web | 4 | Selective builders; escaping and semantic HTML |
| `platformlevel/mails` | 10 | REFACTOR | Framework/service adapters | 4 | Use maintained mail transports |
| `platformlevel/middleware` | 1 | MERGE | Framework/errors + service | 3 | Compare middleware contracts |
| `platformlevel/models` | 37 | MERGE | Framework/emf + service | 3 | Separate domain models from UI models |
| `platformlevel/mvc` | 14 | REPLACE | Framework/service | 3 | Clean hexagonal architecture |
| `platformlevel/neural` | 12 | ARCHIVE | None | 5 | No verified current requirement |
| `platformlevel/os` | 1 | ARCHIVE | None | 5 | Single D file; use standard OS APIs |
| `platformlevel/portals` | 11 | ARCHIVE | None | 5 | Revisit only for specific Neko portal requirements |
| `platformlevel/runtime` | 1 | ARCHIVE | None | 5 | Single D file; no evidence of usable runtime |
| `platformlevel/servers` | 11 | MERGE | Framework/service + Neko Platform | 4 | Compare service lifecycle, avoid duplicated server implementations |
| `platformlevel/services` | 14 | MERGE | Framework/service | 3 | Compare current ports and adapters |
| `platformlevel/sites` | 9 | MERGE | Framework/web | 4 | Review routing and templates |
| `platformlevel/views` | 101 | MERGE | Framework/web | 4 | Extract useful renderers; Tabler and Diet compatibility |
| `platformlevel/web` | 11 | MERGE | Framework/web | 3 | Compare current public API |
| `highlevel/applications` | 1 | ARCHIVE | None | 5 | Single D file; Neko owns product logic |
| `highlevel/data` | 1 | ARCHIVE | None | 5 | Single D file; no demonstrated data capability |

## Aggregators and non-source assets

The 6 remaining D files are legacy aggregators/entry points, disposition REPLACE by successor package exports:
- `baselevel/uim/baselevel.d`
- `highlevel/uim/highlevel.d`
- `infralevel/source/uim/infralevel.d`
- `lowlevel/uim/lowlevel.d`
- `platformlevel/uim/platformlevel.d`
- `source/uim/all.d`

Root and level manifests, lockfiles, editor settings and workflows: ARCHIVE as provenance; rebuild CI and manifests in successors. README and LICENSE: retain historical originals. `uim-test-library` includes a 54,366,680-byte tracked blob; inspect provenance and purpose before any reuse, never copy automatically. All other non-D files belong to their containing package for manual license, fixture, and asset review.

## Verified dependency blockers

- baselevel/core -> uim-vibe; baselevel/oop -> uim-core. Extract pure functions rather than moving the whole core.
- caches, containers, events -> baselevel + errors; errors -> baselevel. Resolve neutral core/errors before dependents.
- logging -> baselevel + consoles; consoles -> baselevel + errors. Remove CLI dependency from logging.
- commands -> baselevel + errors + consoles + events + i18n. Keep CLI independent of application runtime.
- validations and HTTP -> lowlevel; HTML -> infralevel + CSS + models. Avoid importing legacy aggregate layers.

## Execution plan and gates

1. Foundation core: compare legacy and Framework functions against current Foundation; select a small pure slice, record API and callers, add tests before extraction.
2. Foundation neutral errors, collections, events, logging, validation and IO; one reviewable PR per capability. Keep local event and broker concerns separate.
3. Developer CLI: reconcile registry and command handling; no shell execution by default. Framework service/persistence: compare existing ports and adapters before adding code.
4. Framework web/UI and selective Neko integration; prefer Tabler/vibe.d and existing extensions. Inspect archive candidates only on explicit product demand.
5. Release pinned versions, compile representative consumers, maintain compatibility forwarding modules where needed, document replacements, tag final legacy state, then archive only after approval.

Each migration PR must record source SHA/path, target owner, behavior and duplicate review, licenses, dependencies, tests with LDC and DMD, security checks as relevant, API impact and rollback. CI must pass before merge. No deletion, repository archival or main-branch change is authorized by this audit.
