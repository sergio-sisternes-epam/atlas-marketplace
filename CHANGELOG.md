# Changelog

All notable changes to this marketplace catalog are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## Unreleased

### Changed

- `atlas-cartograph` pin from v0.4.3 to v0.4.4 ([release](https://github.com/sergio-sisternes-epam/atlas-cartograph/releases/tag/v0.4.4), peeled commit `95f612acae3900f95526f8d385414461ed5613d7`). v0.4.4 keeps Atlas raw evidence (`*.raw.md` envelopes, `*.raw.blob` payloads, hidden store paths such as `.atlas/receipts/`) out of the graph, previews, and local chat, failing closed on unclassifiable headers; native chat reads mounted pages only through session-bound `search_atlas` and `read_page` canvas actions. It locks its `atlas` dependency to Atlas v0.15.0. Existing consumers must refresh the marketplace index and update their dependency; publication does not update installed extensions.
- `autogenesis` pin from v0.9.1 to v0.9.3 ([release](https://github.com/sergio-sisternes-epam/autogenesis/releases/tag/v0.9.3), peeled commit `9eebe9189c880fc7f7b5a9ab4d8de59f4e213f38`). v0.9.3 aligns its frozen dependency graph with Atlas v0.15.0 and Discuss v0.6.0, passes `--scope store` to the optional help enrichment recall so Atlas mesh recall stays on the validated root, and ships a byte-for-byte `LICENSE` copy beside each of its 22 module `SKILL.md` files so tag installs match local installs. v0.9.2 was not published to this catalog. Existing consumers must refresh the marketplace index and update their dependency; publication does not update installed extensions.
- `discuss` pin from v0.5.0 to v0.6.0 ([release](https://github.com/sergio-sisternes-epam/discuss/releases/tag/v0.6.0), peeled commit `9c3400174177116df6344171f3eb5d1c3909e8de`). v0.6.0 adds a **checkpoint** path (a dated, exhaustive point-in-time index of every node in the discussion), split from the selective constellation, files closed sets offered in a turn as forming options, and aligns its lockfile with Atlas v0.15.0. Existing consumers must refresh the marketplace index and update their dependency; publication does not update installed extensions.
- `atlas-tasks` pin from v0.7.1 to v0.7.2 ([release](https://github.com/sergio-sisternes-epam/atlas-tasks/releases/tag/v0.7.2), peeled commit `a2f1d9f85977dbaa3e514693df22c3bf1559e702`). v0.7.2 pins its CI Atlas smoke checkout to Atlas v0.15.0; no page, frontmatter, schema-key, or overlay change, so no reinstall is needed. Existing consumers must refresh the marketplace index and update their dependency; publication does not update installed extensions.
- `atlas-people` pin from v0.1.3 to v0.1.5 ([release](https://github.com/sergio-sisternes-epam/atlas-people/releases/tag/v0.1.5), peeled commit `02ca619f15f50593f38c10640e6b5031f18e412f`). v0.1.5 is tested with Atlas 0.13.0, 0.13.1, and 0.15.0 on SCHEMA 1.0 and 2.0 stores, with no skill or overlay behaviour change; the minimum stays Atlas 0.13.0. Existing consumers must refresh the marketplace index and update their dependency; publication does not update installed extensions.
- `atlas` pin from v0.14.2 to v0.15.0 ([release](https://github.com/sergio-sisternes-epam/atlas/releases/tag/v0.15.0), peeled commit `080081875dc3a977d2dfc8d4bb829314132268c0`). v0.15.0 adds the SGM(R) raw primitive and JDex support (store contract 0.14.0), an Astro documentation site, and an experimental native Rust CLI (`atlas-rs`). Existing consumers must refresh the marketplace index and update their dependency; publication does not update installed extensions.
- `atlas` pin from v0.13.1 to v0.14.2 ([release](https://github.com/sergio-sisternes-epam/atlas/releases/tag/v0.14.2), peeled commit `768032b7c60cd1dc9329559e5307dc60d2b892d1`). v0.14.2 restores the `okf` marketplace dependency (`okf@atlas`) so installs resolve one Atlas version. Existing consumers must refresh the marketplace index and update their dependency; publication does not update installed extensions.
- `atlas-tasks` pin from v0.7.0 to v0.7.1 ([release](https://github.com/sergio-sisternes-epam/atlas-tasks/releases/tag/v0.7.1), peeled commit `282c479df5299d80aead137f3934ca64d988fc20`). v0.7.1 adds `copilot` to the package's supported targets, alongside agent-skills and cursor. Existing consumers must refresh the marketplace index and update their dependency; publication does not update installed extensions.
- `autogenesis` pin from v0.9.0 to v0.9.1 ([release](https://github.com/sergio-sisternes-epam/autogenesis/releases/tag/v0.9.1), peeled commit `24de97ffd88a0924096c3f3ab7a6a431f76ddb52`). v0.9.1 validates exactly one current `CONTRACT.json` or legacy `SCHEMA.json` through the loaded Atlas CLI and fails closed without store edits. Existing consumers must refresh the marketplace index and update their dependency; publication does not update installed extensions.
- `atlas-people` pin from v0.1.2 to v0.1.3 ([release](https://github.com/sergio-sisternes-epam/atlas-people/releases/tag/v0.1.3), peeled commit `c4e85ae8a21b4cef7358359c0e7859873d2bbe7e`). Existing consumers must refresh the marketplace index and update their dependency; publication does not update installed extensions.
- Marketplace tooling baseline updated from apm-cli 0.30.0 to 0.35.0. CI validates the marketplace schema, uses strict metadata and version checks while packing, and runs the read-only `--check-clean` drift gate. The generated catalog was refreshed: APM 0.35.0 emits peeled commit SHAs for annotated refs (the previous catalog held tag-object SHAs).
- `autogenesis` pin from v0.8.1 to v0.9.0 (`5dbf95e88da31f24848ca3352e0f83525f2c6719`). v0.9.0 removes the `specify` behavioural contract without an alias, accepts `waza` or `deferred:<reason>`, and requires Atlas v0.13.0 or later. Existing consumers must refresh the marketplace index and update their dependency; publication does not update installed extensions.
- `atlas-tasks` pin from v0.6.1 to v0.7.0 (`8d8e1db954ec75cc379f8c575d49d8cd3d9f3388`). v0.6.2 made the overlay carry only Atlas contract keys (installs on SCHEMA 2.0 stores); v0.6.3 renamed the read verb to `recall`; v0.7.0 writes a generated `index.md` in every task-list folder so Atlas compile's `index_md_present` stays green, plus `scripts/list-folder-index.py` to backfill existing stores. Install remains `atlas-tasks@atlas`. Existing consumers must refresh the marketplace index and update the dependency; publication does not update installed extensions.
- `atlas` pin from v0.13.0 to v0.13.1 (`b012e92ef10aaaee451e99253ea2968066521ec7`), a patch release of fixes: the overlay package-metadata extension slot is accepted on contract envelope 2.0 stores so released atlas-tasks overlays install there; `schema upgrade --to 2.0` previews and refuses when installed overlays would fail; schema install and uninstall take the store upgrade lock. Install remains `atlas@atlas`. Existing consumers must refresh the marketplace index and update the dependency; publication does not update installed extensions.
- `atlas` pin from v0.12.0 to v0.13.0 (`b0b101243ffae8f6da16ab4d139057b4f29a01a5`), which ships the four-layer memory model (index/schema/gist/memory as optional progressive disclosure), the `CONTRACT.json` contract file with the `0.13.0` store stamp, `memory-migrate` (contract-file migration and opt-in restamp of 0.13.0-beta.3/4/7 stores), the atlas-memorise/recall/forget/optimise operator paths and the standalone `atlas_optimise.py` helper. Stores stamped 0.13.0-beta.3/beta.4/beta.7 keep working unchanged; Atlas 0.12.0 stores need `memory-migrate --batch contract-file` before using the new layers. Install remains `atlas@atlas`. Existing consumers must refresh the marketplace index and update the dependency; publication does not update installed extensions.
- `autogenesis` pin from v0.8.0 to v0.8.1 (`f901d0df2ac04a4641b78b1c7f2100185725a4b1`), which refreshes Discuss to catalog `v0.5.0`, drops `APM_READ_TOKEN` from Autogenesis CI now that Atlas-family sources are public, and aligns the APM package description with the README purpose lede. Install remains `autogenesis@atlas`. Existing consumers must refresh the marketplace index and update the dependency; publication does not update installed extensions.
- `discuss` pin from v0.4.0 to v0.5.0 (`480fc5fc9f0b1c280cd2301dccbf76ff63ddbc4e`), which stores live discussion in the confirmed Atlas of the active project. `discuss-atlas` stays that package repository's own Atlas. Install remains `discuss@atlas`. Existing consumers must refresh the marketplace index and update the dependency; publication does not update installed extensions.
- `atlas-cartograph` pin from v0.4.2 to v0.4.3 (`4470256eca4379af8715773a80d6664843b524a2`), which ships idle rotation speed control. Install remains `atlas-cartograph@atlas`. Existing consumers must refresh the marketplace index and update the dependency; publication does not update installed extensions.

### Fixed

- Catalog `ref` pins from raw commit SHAs to cloneable release tags so Copilot
  plugin install (`git clone --branch <ref>`) succeeds. Package versions and
  peeled commits are unchanged: `okf` `v0.2.1`, `atlas` `v0.12.0`, `discuss`
  `v0.4.0`, `think` `v0.1.0`, `atlas-cartograph` `v0.4.2`, `autogenesis`
  `v0.7.0`. Generated `sha` values are the GitHub objects `apm pack` writes
  for those tags (annotated tag objects except lightweight
  `atlas-cartograph`). Existing consumers must refresh the marketplace index;
  publication does not update installed extensions.

### Added

- `docs-versioning` catalog entry at v0.1.0 ([release](https://github.com/sergio-sisternes-epam/docs-versioning/releases/tag/v0.1.0), peeled commit `fb036bd29b914dd81c906470282181eb904eb746`). It is the first skill in the `docs-*` documentation strategy family and helps adopt, verify, and operate multi-version Astro/Starlight documentation on GitHub Pages. Use `docs-versioning@atlas`. Existing consumers must refresh the marketplace index and update their dependency; publication does not update installed extensions.
- `atlas-tasks` catalog entry at v0.6.1 (`26c56a823d93d6eed762de8bafcf89f2a732ed08`): distributed Atlas task discipline (task lists, colocated task bodies, core `task` pages as pointers). Needs Atlas 0.12.0 or later; mount the overlay with `atlas schema install`. At v0.6.1 the overlay installs on SCHEMA 1.0 stores only. Install as `atlas-tasks@atlas`.
- `atlas-people` catalog entry at v0.1.2 (`605ee9a7c20d3c68af37cb410ca43be67475574c`): people Atlas skill (query and remember people and typed relationships on an operator-supplied store; one-shot Apple Notes import). Composes with an installed `atlas`; declares no APM dependencies. Install as `atlas-people@atlas`.
- GitHub issue and pull request templates for bugs, features, and contribution
  checks.
- Catalog entries for Atlas-ecosystem packages pinned to latest stable release commits:
  - `atlas` v0.9.0 (`2b6659e5440886c7abbd9ad10686fa3a0100813b`)
  - `discuss` v0.3.8 (`d77c9f9c4c952d327811bfec9cfa764a6c56d1d6`)
  - `think` v0.1.0 (`874613a67018c74ee95f857416fb315d2f80b92b`)
  - `atlas-cartograph` v0.1.1 (`3f9fe350cb745b2b122a5d1d667f98ac5783f1b8`)
  - `autogenesis` v0.4.1 (`990d4f1a3e761bafb0385c91a0afbde38b3bd9ea`)

### Changed

- `autogenesis` pin from v0.7.0 to v0.8.0 (`0765ea4dc4d4769f120239c795a3055093c971f5`), which ships parent-routed **help** and **getting-started** operations. Install remains `autogenesis@atlas`. Existing consumers must refresh the marketplace index and update the dependency; publication does not update installed extensions.
- Catalog table in `README.md` now links each package source to its GitHub repository main page. Pins, versions, and marketplace visibility are unchanged.
- Canonical first consumer install example is now `apm install atlas@atlas` instead of `okf@atlas`. Pins, versions, and marketplace visibility are unchanged.
- Marketplace catalog description from private to public registry-only wording (`Public Atlas APM marketplace (registry only). It indexes external packages and their dependencies; it does not vendor their source.`). Catalog package descriptions now match each package README lede. Pins, versions, and the consumer install path are unchanged: `apm marketplace add sergio-sisternes-epam/atlas-marketplace --name atlas`.
- `atlas-cartograph` pin from v0.4.1 to v0.4.2 (`9dcb9347f0c66d20a9607d2adc0474b69dd004f6`), which ships Apache-2.0 LICENSE on the pinned tree. Install remains `atlas-cartograph@atlas`. Existing consumers must refresh the marketplace index and update the dependency; publication does not update installed extensions.
- `discuss` pin from v0.3.10 to v0.4.0 (`af2d2fa4759c00d4ae77115c0fe710c439f8c958`), which ships runtime **help** and **getting-started** modules. Install remains `discuss@atlas`. Existing consumers must refresh the marketplace index and update the dependency; publication does not update installed extensions.
- `AGENTS.md` catalog pins and runtime-path notes now match the Atlas v0.12.0 pin: help and getting-started are shipped; visualise remains unimplemented.
- `atlas` pin from v0.11.2 to v0.12.0 (`40e11c65e243236850c26fc6cd5a04acdd483eb4`), which ships runtime **help** and **getting-started** modules. Existing consumers must refresh the marketplace index and update the dependency; publication does not update installed extensions.
- Root `README.md` restructured to the catalog family outline (purpose, why,
  catalog table, install, use, related, contributing, license). Ruleset and CI
  internals stay in `CONTRIBUTING.md`.
- Root `README.md` Install documents only the public marketplace path
  (`apm marketplace add … --name atlas` then `apm install <pkg>@atlas`). Git-tag,
  clone, and post-install CLI setup are not consumer install methods.
- `autogenesis` pin from v0.6.0 to v0.7.0 (`9b8763a362d69faf3eeb99612cd307078c19a881`). v0.7.0 nest-loads catalog `think@atlas` from think-challenge, think-grill, and think-ramble wrappers instead of vendored think procedure. Existing consumers must refresh the marketplace index and update the dependency; publication does not update installed extensions.
- Consumer documentation now describes this catalog as a public registry-only marketplace. Register with `apm marketplace add sergio-sisternes-epam/atlas-marketplace --name atlas` and install as `pkg@atlas`. After a catalog merge, consumers must still run `apm marketplace update atlas` and update dependencies; publication does not update installed packages.
- `autogenesis` pin from v0.4.3 to v0.6.0 (`04e3a83c662fb61b22a9959979185049a25810ea`). v0.6.0 removes the parent-routed Discuss adapter; durable discussion is catalog `discuss@atlas`. Existing consumers must refresh the marketplace index and update the dependency; publication does not update installed extensions.
- Repository licensing changed from MIT to Apache-2.0.
- `atlas-cartograph` pin from v0.4.0 to v0.4.1 (`961297c0b88a65473e8922fe14aee937d481c059`), which resolves `atlas` through marketplace `atlas` (`atlas@atlas`).
- `autogenesis` pin from v0.4.2 to v0.4.3 (`b6d8556e183c78cc0293feaa096e0db3b0cbdc01`), which resolves Atlas, OKF, Discuss, and Think through marketplace `atlas` (`pkg@atlas`).
- `discuss` pin from v0.3.9 to v0.3.10 (`c1c0936d9a0346dce7d877646046c918de335d69`), which resolves `atlas` through marketplace `atlas` (`atlas@atlas`).
- `atlas` pin from v0.11.1 to v0.11.2 (`579e8090273ce991ea0717abed0775dc03f28de2`), which resolves `okf` through marketplace `atlas` (`okf@atlas`).
- Catalog identity from `sergio-sisternes-epam` to `atlas`. GitHub repository renamed to `sergio-sisternes-epam/atlas-marketplace`. Consumers must register with `apm marketplace add sergio-sisternes-epam/atlas-marketplace --name atlas` and install as `pkg@atlas`.
- `atlas` pin from v0.11.0 to v0.11.1 (`75b7d317d7619d14951d9e2ecc163d87b9c10f38`), which connects Atlas help knowledge and Cartograph onboarding design. This is a knowledge/design release only; runtime help, getting-started, and visualise paths remain unimplemented.
- `atlas-cartograph` pin from v0.3.0 to v0.4.0 (`0e391ffb530252874b5ed163a17228a471789a12`), which improves session chat, full-screen citation navigation, draft retention, and the Options and search layout.
- `atlas` pin from v0.10.0 to v0.11.0 (`1c5a4158d5ff091bc2de78d6303cddf7e9bb4418`), which adds shared vs dedicated store hosting (`atlas store init` / `store rehost`).
- Default-branch governance now uses an active ruleset requiring PRs, up-to-date `validate-and-pack` checks, and resolved review conversations, with no force pushes, deletion, or bypass actors. Copilot review is automatically requested for non-draft PRs and new pushes; the owner approved zero required approvals for the single-maintainer workflow.
- `atlas-cartograph` pin from v0.2.0 to v0.3.0 (`fe6de71e56422bda09dd0a92cf59d683d883e396`), which adds volumetric galaxies and an always-visible "Search stars" toolbar input with keyboard-accessible results.
- `atlas` pin from v0.9.1 to v0.10.0 (`3818586da56331949b03fe746ef21693d3c84169`), which adds opt-in SCHEMA 2.0 Semantic Memory Recall.
- `atlas` pin from v0.9.0 to v0.9.1 (`a1074e5dfd8cc8236132e7615063628407e35b6a`), which resolves `okf` through this marketplace instead of a git SHA.
- `discuss` pin from v0.3.8 to v0.3.9 (`95b51910378fa8245b67e70a42cbf1be840b620b`), which resolves `atlas` through this marketplace instead of git tag `v0.8.15`.
- `autogenesis` pin from v0.4.1 to v0.4.2 (`01000d02c4c3588a4afc75a967f7d6002d116c9b`), which resolves Atlas, OKF, Discuss, and Think through this marketplace instead of git shorthands.
- Catalog identity from `apm-marketplace` to `sergio-sisternes-epam`. Consumers must register with `apm marketplace add sergio-sisternes-epam/apm-marketplace --name sergio-sisternes-epam` and install as `pkg@sergio-sisternes-epam`.
- `atlas-cartograph` pin from v0.1.0 to v0.1.1 (`3f9fe350cb745b2b122a5d1d667f98ac5783f1b8`).
- `atlas-cartograph` pin from v0.1.1 to v0.2.0 (`584c6843fd04e0fe27c2ba67bb9be67158b37a4c`), which adds schema-aware Core/contribution type layers, consistent navigation-index labels, hookless native startup, and state-preserving reload.
- `okf` pin from `d734f78c384e767e52ab81bf4c02ca5940d56363` to v0.2.1 (`5246f7b193b58a32ac8a15fc76aedf37c42b042c`).
- Marketplace CI adapter pin from `apm-cli==0.28.0` to `apm-cli==0.30.0` so pack and drift checks match local generation.
