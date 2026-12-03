# New Packagist packages

Hourly lists of packages newly created on
[Packagist.org](https://packagist.org/), the default package registry for
[Composer](https://getcomposer.org/). New packages are discovered through
Packagist's [metadata changes feed](
https://packagist.org/metadata/changes.json), which lists every package
updated since a cursor timestamp; because the feed does not distinguish new
packages from updates, each touched package is checked against its p2
metadata, whose earliest version release date decides whether the package was
created inside the window.
A GitHub Actions workflow runs every hour, fetches the packages created since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-packagist-packages-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-03 23:21 UTC

New packages created between 2026-12-03 22:20 UTC and 2026-12-03 23:21 UTC.

[Full CSV](data/new-packagist-packages-2026-12-03T23-21-43-913215Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-03 22:21:53 | [r2soft/credenciais](https://www.nuget.org/packages/r2soft%2Fcredenciais) | 1.0.0 | R2 Soft - Informática e Softw… | R2 Soft - Cifra e decifra credenciais guardadas no banco de dados |
| 2026-12-03 22:35:39 | [schivei/azure-artifacts](https://www.nuget.org/packages/schivei%2Fazure-artifacts) | v0.0.1 |  | Composer plugin for Azure Artifacts Universal Packages |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
