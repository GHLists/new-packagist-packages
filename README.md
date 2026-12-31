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

## Latest list — 2026-12-31 02:22 UTC

New packages created between 2026-12-31 01:23 UTC and 2026-12-31 02:22 UTC.

[Full CSV](data/new-packagist-packages-2026-12-31T02-22-12-329934Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-31 01:48:36 | [taknone/asyncio](https://www.nuget.org/packages/taknone%2Fasyncio) | v1.0.2 | Tak None | A high-performance async framework for PHP supporting Swoole and Revolt loops w… |
| 2026-12-31 02:08:04 | [onstage2426/fuzor-scout](https://www.nuget.org/packages/onstage2426%2Ffuzor-scout) | v1.0.0 | Onstage2426 | Laravel Scout engine for Fuzor: full-text search with typo tolerance, filters,… |
| 2026-12-31 02:13:14 | [semitexa/os-apps](https://www.nuget.org/packages/semitexa%2Fos-apps) | 2026.12.31.0130 | Semitexa | Semitexa OS app that says who opens which app: turn an app on, off or restricte… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
