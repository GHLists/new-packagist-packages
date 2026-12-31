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

## Latest list — 2026-12-31 18:21 UTC

New packages created between 2026-12-31 17:20 UTC and 2026-12-31 18:21 UTC.

[Full CSV](data/new-packagist-packages-2026-12-31T18-21-31-039039Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-31 17:22:24 | [diepxuan/laravel-catalog](https://www.nuget.org/packages/diepxuan%2Flaravel-catalog) | 5.2.5 | Tran Ngoc Duc | Catalog package for DXPanel |
| 2026-12-31 17:53:08 | [adachsoft/composer-dependency-analyser-lib](https://www.nuget.org/packages/adachsoft%2Fcomposer-dependency-analyser-lib) | v0.1.0 | Arkadiusz Adach | Framework-independent PHP wrapper for shipmonk/composer-dependency-analyser: pr… |
| 2026-12-31 18:02:17 | [assinafy/filament-plugin](https://www.nuget.org/packages/assinafy%2Ffilament-plugin) | v1.0.0 | Assinafy SDK Contributors | Filament plugin for Assinafy electronic signatures: send documents, manage sign… |
| 2026-12-31 18:12:16 | [sergeytsalkov/brooce2-php-api](https://www.nuget.org/packages/sergeytsalkov%2Fbrooce2-php-api) | v0.1.0 |  | Adds jobs to brooce2, and manages its jobs and crons |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
