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

## Latest list — 2026-12-29 18:19 UTC

New packages created between 2026-12-29 17:23 UTC and 2026-12-29 18:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-29T18-19-46-101389Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-29 17:28:34 | [lakamark/nomad-relay-skeleton](https://www.nuget.org/packages/lakamark%2Fnomad-relay-skeleton) | v0.1.0-alpha.1 |  | Starter application for NomadRelay. |
| 2026-12-29 17:49:51 | [pierotto/monitoring](https://www.nuget.org/packages/pierotto%2Fmonitoring) | 1.1.0 | Petr Gala | Health checks for Symfony applications: HTTP, database, message queues and your… |
| 2026-12-29 17:53:59 | [ericktucto/touch-console](https://www.nuget.org/packages/ericktucto%2Ftouch-console) | v0.1.0 | Erick Tucto | A console for Touch applications: list the routes and more, with symfony/console |
| 2026-12-29 18:06:18 | [boxingapi/php-sdk](https://www.nuget.org/packages/boxingapi%2Fphp-sdk) | v1.0.0 | Boxing API | Official PHP client for the Boxing API: boxing results, fighter records, world… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
