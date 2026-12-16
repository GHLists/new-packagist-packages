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

## Latest list — 2026-12-16 10:19 UTC

New packages created between 2026-12-16 09:19 UTC and 2026-12-16 10:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-16T10-19-11-830888Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-16 09:49:18 | [skeylup/owlogs-agent-php](https://www.nuget.org/packages/skeylup%2Fowlogs-agent-php) | v1.1.0 | Skeylup | Owlogs agent — ship Laravel logs to an Owlogs server for aggregation and viewin… |
| 2026-12-16 09:49:57 | [serkansyalcin/laravel-cascade-preview](https://www.nuget.org/packages/serkansyalcin%2Flaravel-cascade-preview) | v0.1.0 | Serkan Yalçın | Preview the database rows affected by MySQL ON DELETE CASCADE constraints befor… |
| 2026-12-16 09:53:42 | [biigle/hifis-kpis](https://www.nuget.org/packages/biigle%2Fhifis-kpis) | v1.0 | Martin Zurowietz | BIIGLE module for KPI tracking as a HIFIS service. |
| 2026-12-16 10:10:36 | [nubos/starterkit](https://www.nuget.org/packages/nubos%2Fstarterkit) | v1.96.0 |  | A Laravel starter kit for multi-tenant business applications. Start with teams,… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
