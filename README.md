# atlas-marketplace

Public Atlas APM marketplace **registry only**. It indexes external packages and their dependencies; it does not vendor their source.

## Why

This is the public registry for the Atlas family. It is **not** a skill, and
it is **not** the source tree for the packages it lists. 

## Catalog

| Package | Source | Release | Pin |
| --- | --- | --- | --- |
| [`okf`](https://github.com/sergio-sisternes-epam/okf) | [sergio-sisternes-epam/okf](https://github.com/sergio-sisternes-epam/okf) | v0.2.1 | tag `v0.2.1` (SHA `5246f7b193b58a32ac8a15fc76aedf37c42b042c`) |
| [`atlas`](https://github.com/sergio-sisternes-epam/atlas) | [sergio-sisternes-epam/atlas](https://github.com/sergio-sisternes-epam/atlas) | v0.15.0 | tag `v0.15.0` (SHA `080081875dc3a977d2dfc8d4bb829314132268c0`) |
| [`discuss`](https://github.com/sergio-sisternes-epam/discuss) | [sergio-sisternes-epam/discuss](https://github.com/sergio-sisternes-epam/discuss) | v0.6.0 | tag `v0.6.0` (SHA `9c3400174177116df6344171f3eb5d1c3909e8de`) |
| [`think`](https://github.com/sergio-sisternes-epam/think) | [sergio-sisternes-epam/think](https://github.com/sergio-sisternes-epam/think) | v0.1.0 | tag `v0.1.0` (SHA `874613a67018c74ee95f857416fb315d2f80b92b`) |
| [`atlas-cartograph`](https://github.com/sergio-sisternes-epam/atlas-cartograph) | [sergio-sisternes-epam/atlas-cartograph](https://github.com/sergio-sisternes-epam/atlas-cartograph) | v0.4.4 | tag `v0.4.4` (SHA `95f612acae3900f95526f8d385414461ed5613d7`) |
| [`autogenesis`](https://github.com/sergio-sisternes-epam/autogenesis) | [sergio-sisternes-epam/autogenesis](https://github.com/sergio-sisternes-epam/autogenesis) | v0.9.3 | tag `v0.9.3` (SHA `9eebe9189c880fc7f7b5a9ab4d8de59f4e213f38`) |
| [`atlas-tasks`](https://github.com/sergio-sisternes-epam/atlas-tasks) | [sergio-sisternes-epam/atlas-tasks](https://github.com/sergio-sisternes-epam/atlas-tasks) | v0.7.2 | tag `v0.7.2` (SHA `a2f1d9f85977dbaa3e514693df22c3bf1559e702`) |
| [`atlas-people`](https://github.com/sergio-sisternes-epam/atlas-people) | [sergio-sisternes-epam/atlas-people](https://github.com/sergio-sisternes-epam/atlas-people) | v0.1.5 | tag `v0.1.5` (SHA `02ca619f15f50593f38c10640e6b5031f18e412f`) |
| [`docs-versioning`](https://github.com/sergio-sisternes-epam/docs-versioning) | [sergio-sisternes-epam/docs-versioning](https://github.com/sergio-sisternes-epam/docs-versioning) | v0.1.0 | tag `v0.1.0` (SHA `fb036bd29b914dd81c906470282181eb904eb746`) |

`docs-versioning` is the first skill in the `docs-*` documentation strategy family.

Pin column SHAs are peeled commits (`tag^{}`). APM 0.35.0 generates the same
peeled commit SHA in each catalog entry; do not hand-edit generated `sha`
values.

## Install

Add the catalog once, then install packages from it:

```bash
apm marketplace add sergio-sisternes-epam/atlas-marketplace --name atlas
apm install atlas@atlas
```

`--name atlas` is required so installs and package deps resolve as `pkg@atlas`.
Without it, `apm marketplace add` defaults the local name to the GitHub repo
(`atlas-marketplace`). Re-add if you previously registered this catalog as
`sergio-sisternes-epam`, `apm-marketplace`, or `me`. 

Other packages: `okf@atlas`, `discuss@atlas`, `think@atlas`,
`atlas-cartograph@atlas`, `autogenesis@atlas`, `atlas-tasks@atlas`,
`atlas-people@atlas`, `docs-versioning@atlas`.

## Use

Add the catalog, then install one package:

```bash
apm marketplace add sergio-sisternes-epam/atlas-marketplace --name atlas
apm install atlas@atlas
```

## Related

This repository is **registry only**. Package source, issues, and releases live
in the repositories listed in the catalog table. Do not vendor those trees here.

## Contributing

Pin changes only via pull request to `main`. See [CONTRIBUTING.md](CONTRIBUTING.md)
for the pin-update procedure.

## License

Copyright 2026 Sergio Sisternes.

Licensed under the [Apache License 2.0](LICENSE).
