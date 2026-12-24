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

## Latest list — 2026-12-24 06:20 UTC

New packages created between 2026-12-24 05:22 UTC and 2026-12-24 06:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-24T06-20-25-925144Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-24 05:48:44 | [diepxuan/laravel-catalog](https://www.nuget.org/packages/diepxuan%2Flaravel-catalog) | 3.5.6 | Tran Ngoc Duc | Catalog package for DXPanel |
| 2026-12-24 05:49:10 | [mimon/kafka-filter](https://www.nuget.org/packages/mimon%2Fkafka-filter) | v1.0.0 | Mimon | Reusable Filament (v3, v4 & v5) plugin and Laravel filter engine for filtering… |
| 2026-12-24 06:13:58 | [psolutions/enzona-api-bundle](https://www.nuget.org/packages/psolutions%2Fenzona-api-bundle) | v0.1.0 | Francisco Izquierdo | SDK de la Payment API de ENZONA para Symfony. |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
