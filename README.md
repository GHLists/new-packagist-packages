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

## Latest list — 2026-11-30 08:23 UTC

New packages created between 2026-11-30 07:19 UTC and 2026-11-30 08:23 UTC.

[Full CSV](data/new-packagist-packages-2026-11-30T08-23-11-031065Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-11-30 07:20:27 | [denetorus/galaxy-db-migration-postgres](https://www.nuget.org/packages/denetorus%2Fgalaxy-db-migration-postgres) | v0.1.0 |  | PostgreSQL implementation for GalaxyDBMigration. |
| 2026-11-30 07:35:25 | [kuiper/console](https://www.nuget.org/packages/kuiper%2Fconsole) | v0.9.0 | Ye Wenbin | Symfony console application integration |
| 2026-11-30 07:35:25 | [kuiper/runtime](https://www.nuget.org/packages/kuiper%2Fruntime) | v0.9.0 | Ye Wenbin | Application runtime runners (php -S, Swoole, FrankenPHP) |
| 2026-11-30 07:48:09 | [kuiper/otel](https://www.nuget.org/packages/kuiper%2Fotel) | v0.9.0 | Ye Wenbin | OpenTelemetry metrics & traces integration |
| 2026-11-30 07:52:43 | [koderia-creative-lab/laravel-monnify](https://www.nuget.org/packages/koderia-creative-lab%2Flaravel-monnify) | v1.0.0 | Koderia Creative Lab | A modern Laravel client and driver for the Monnify payment gateway. |
| 2026-11-30 08:00:16 | [crea-troyes/easyframe](https://www.nuget.org/packages/crea-troyes%2Feasyframe) | V3.0.0 |  | Starter PHP procédural ultra-léger (Version 3.00). |
| 2026-11-30 08:17:05 | [koderia-creative-lab/laravel-sendbox](https://www.nuget.org/packages/koderia-creative-lab%2Flaravel-sendbox) | v1.0.0 | Koderia Creative Lab | A modern Laravel client for the Sendbox shipping and logistics API. |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
