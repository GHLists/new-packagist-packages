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

## Latest list — 2026-12-11 12:19 UTC

New packages created between 2026-12-11 11:22 UTC and 2026-12-11 12:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-11T12-19-11-392621Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-11 11:29:41 | [def-studio/filament-daterange](https://www.nuget.org/packages/def-studio%2Ffilament-daterange) | 5.0.0 | Fabio Ivona | A date range picker and table filter for Filament |
| 2026-12-11 11:34:12 | [devsitarget/sdk-eadplataforma-php](https://www.nuget.org/packages/devsitarget%2Fsdk-eadplataforma-php) | 1.0.0 |  | SDK PHP para integração com a API da EAD Plataforma |
| 2026-12-11 11:42:35 | [myzik/quack](https://www.nuget.org/packages/myzik%2Fquack) | v0.2.0 |  | Fast OpenAPI to PHP client and model generator (native Rust binary). Drop-in co… |
| 2026-12-11 12:05:56 | [webservco/discogs-api-client](https://www.nuget.org/packages/webservco%2Fdiscogs-api-client) | v0.0.1 | Radu Maier | A PHP component/library. Discogs API client: rate-limited requests with retries… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
