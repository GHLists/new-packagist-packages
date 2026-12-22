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

## Latest list — 2026-12-22 00:20 UTC

New packages created between 2026-12-21 23:22 UTC and 2026-12-22 00:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-22T00-20-11-089672Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-21 23:33:48 | [drnixx/yii2-telegram](https://www.nuget.org/packages/drnixx%2Fyii2-telegram) | 10.5.0 | Nick Panteleeff | The Telegram integration for the Yii framework |
| 2026-12-22 00:07:27 | [bugfix666/laravel-postgres-rls](https://www.nuget.org/packages/bugfix666%2Flaravel-postgres-rls) | v0.1.0 |  | Explicit PostgreSQL row-level security context and policy management for Laravel |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
