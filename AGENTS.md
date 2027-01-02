# Agent notes for atlas-marketplace

This repository is a **public**, **registry-only** Atlas APM marketplace. It
indexes external packages; it does not vendor skill source trees.

## Source versus generated

| Path | Role |
|------|------|
| `apm.yml` | Authoritative marketplace catalog (`marketplace.packages`) |
| `.claude-plugin/marketplace.json` | Generated consumer catalog; do not edit by hand |
| `LICENSE` | Apache License 2.0 terms for this repository |
| `.github/workflows/marketplace-ci.yml` | CI adapter: layout/schema validate → `apm pack` (apm-cli 0.39.4) → read-only and Git drift checks |
| `README.md` | Consumer README: purpose, catalog pins, install/use |
| `CONTRIBUTING.md` | Pin-update and PR procedure |
| `CHANGELOG.md` | User-visible catalog history (`Unreleased` first) |
| `.github/ISSUE_TEMPLATE/` | Bug and feature issue templates |
| `.github/PULL_REQUEST_TEMPLATE.md` | Pull request checklist |

Do not add `SKILL.md` or `.apm/skills/` at the marketplace root.

## Current catalog pins

Pins are cloneable release tags (`v{version}`) for the latest verified stable
GitHub release of each external package. Do not set `ref` to a raw commit SHA:
Copilot and `git clone --branch` cannot fetch a SHA.

After `apm pack` (apm-cli 0.39.4), generated `sha` is the peeled commit for
the release tag. Do not hand-edit `.claude-plugin/marketplace.json`; the pack
drift check regenerates it. Values in parentheses below are peeled commits
(`tag^{}`) for provenance.

- `okf` → `sergio-sisternes-epam/okf` @ `v0.2.1` (`5246f7b193b58a32ac8a15fc76aedf37c42b042c`)
- `atlas` → `sergio-sisternes-epam/atlas` @ `v0.15.0` (`080081875dc3a977d2dfc8d4bb829314132268c0`)
- `discuss` → `sergio-sisternes-epam/discuss` @ `v0.6.0` (`9c3400174177116df6344171f3eb5d1c3909e8de`)
- `think` → `sergio-sisternes-epam/think` @ `v0.1.0` (`874613a67018c74ee95f857416fb315d2f80b92b`)
- `atlas-cartograph` → `sergio-sisternes-epam/atlas-cartograph` @ `v0.4.4` (`95f612acae3900f95526f8d385414461ed5613d7`)
- `autogenesis` → `sergio-sisternes-epam/autogenesis` @ `v0.9.3` (`9eebe9189c880fc7f7b5a9ab4d8de59f4e213f38`)
- `atlas-tasks` → `sergio-sisternes-epam/atlas-tasks` @ `v0.7.2` (`a2f1d9f85977dbaa3e514693df22c3bf1559e702`)
- `atlas-people` → `sergio-sisternes-epam/atlas-people` @ `v0.1.5` (`02ca619f15f50593f38c10640e6b5031f18e412f`)
- `docs-versioning` → `sergio-sisternes-epam/docs-versioning` @ `v0.1.0` (`fb036bd29b914dd81c906470282181eb904eb746`)

Never modify those upstream repositories from this marketplace.

Atlas v0.13.1 resolves `okf` through this marketplace (`okf@atlas`). It ships
runtime **help** and **getting-started** modules, the four-layer memory model,
and `memory-migrate`. On contract envelope 2.0 stores an overlay may carry one
package-metadata extension slot, and `schema upgrade --to 2.0` checks installed
overlays before applying. Visualise remains unimplemented. There is no dedicated
sleep or consolidate command.
Discuss v0.6.0 resolves `atlas` through this marketplace (`atlas@atlas`); its lockfile is aligned with Atlas v0.15.0. It stores live discussion in the confirmed Atlas of the active project. `discuss-atlas` stays that package repository's own Atlas. It still ships runtime **help** and **getting-started** modules. v0.6.0 adds a **checkpoint** path (a dated, exhaustive point-in-time index of every node in the discussion), split from the selective constellation, and files closed sets offered in a turn as forming options.
Atlas-cartograph v0.4.4 resolves `atlas` through this marketplace (`atlas@atlas`); its lockfile is aligned with Atlas v0.15.0. It ships Apache-2.0 LICENSE on the pinned tree and idle rotation speed control. v0.4.4 keeps Atlas raw evidence (`*.raw.md`, `*.raw.blob`, hidden store paths such as `.atlas/receipts/`) out of the graph, previews, and local chat, failing closed on unclassifiable headers; native chat reads mounted pages only through session-bound `search_atlas` and `read_page` canvas actions.
Autogenesis v0.9.3 accepts exactly one valid `CONTRACT.json` or legacy `SCHEMA.json` subject store through the loaded Atlas validator; it rejects missing, ambiguous, unreadable, malformed, symlinked, or unsupported contracts without store edits. It requires Atlas v0.13.0 or later. Its `behavioural_contract` accepts `waza` or `deferred:<reason>`; the removed `specify` value is rejected without an alias. v0.9.3 aligns its lockfile with Atlas v0.15.0 and Discuss v0.6.0, passes `--scope store` to the optional help enrichment recall so mesh recall stays on the validated root, and ships a `LICENSE` copy beside each module `SKILL.md`.
Atlas-tasks v0.7.1 requires an installed Atlas (Atlas 0.12.0 or later) and a target Atlas the user names; it does not declare `atlas@atlas` as an APM dependency. It mounts its overlay onto that Atlas with `atlas schema install <atlas-tasks-package>/contributions/atlas-tasks --root <atlas-root>` and then `atlas compile`. Since v0.6.2 the overlay carries only Atlas contract keys, so it installs on SCHEMA 1.0 and 2.0 stores. v0.7.0 writes a generated `index.md` in each task-list folder so Atlas compile's `index_md_present` stays green, and ships `scripts/list-folder-index.py` (dry run, idempotent) to backfill existing stores. v0.7.1 adds `copilot` to the package's supported targets, alongside agent-skills and cursor. v0.7.2 pins its CI Atlas smoke checkout to Atlas v0.15.0; no page, schema-key, or overlay change, so no reinstall is needed.
Atlas-people v0.1.5 (tested with Atlas 0.13.0, 0.13.1, and 0.15.0; minimum Atlas 0.13.0) ships placeholders only and lets the operator choose any Atlas; install-config values are suggested defaults, not confirmation. Before a write, the operator must confirm the specific target and push remote for that run (`atlas_target: confirmed`); a changed target needs confirmation again. Visibility notes for shared, work/project, or public targets are advisory, but public or unknown-visibility targets also require a separate explicit public-visibility acknowledgement before the overlay mount and first write. It composes with an installed `atlas` plus an Atlas compile/commit/push helper and, for the one-shot import, an Apple Notes reader skill; it declares no APM dependencies, and those two helpers are not in this catalog.

`docs-versioning` v0.1.0 is the first skill in the `docs-*` documentation strategy
family. It helps adopt, verify, and operate multi-version Astro/Starlight
documentation on GitHub Pages.

## Published marketplace name

Catalog `name` is `atlas`. Consumers must register with:

```bash
apm marketplace add sergio-sisternes-epam/atlas-marketplace --name atlas
apm install atlas@atlas
```

Canonical first consumer install is `atlas@atlas`. Package deps and installs use `pkg@atlas`. Do not use the GitHub-repo default
`atlas-marketplace` or a previous local alias such as `sergio-sisternes-epam`,
`apm-marketplace`, or `me`.

`apm marketplace audit` bypass warnings come from upstream git-shorthand
`dependencies.apm`. Fix those in the package repositories (child sessions),
then re-pin here. Do not edit those repos from this marketplace worktree.

## Catalog change procedure

1. Change only `marketplace.packages[]` in `apm.yml` (name, source, version, cloneable release-tag `ref`, description). Keep `version` aligned with the package manifest at the pinned release. `ref` must be a tag `git clone --branch` can fetch (Atlas pattern `v{version}`). Verify the tag peels to the expected commit before changing. Immutability is the generated `sha` in `.claude-plugin/marketplace.json`.
2. With apm-cli 0.39.4 (same pin as CI), run
   `apm marketplace validate atlas`, `apm pack --strict-metadata
   --check-versions`, and `apm pack --check-clean --check-versions`.
   The last command is a read-only drift check; CI also checks Git drift.
3. Commit the matching `.claude-plugin/marketplace.json`.
4. Keep `AGENTS.md`, `CHANGELOG.md`, `CONTRIBUTING.md`, and `README.md` aligned.
5. Open a pull request; publish is merge to `main` after review and CI.

## Default-branch governance

The active `Protect default branch` ruleset targets the default branch (`main`).
It requires PRs, up-to-date `validate-and-pack` from GitHub Actions, and resolved
review conversations; force pushes, deletion, and bypasses are not allowed.
Copilot review is requested on non-draft PRs and new pushes. The owner approved
zero required approvals for this single-maintainer repository. Do not treat an
automatic review request as completed review or as authority to merge.
