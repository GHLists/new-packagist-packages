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

## Latest list — 2026-12-27 02:20 UTC

New packages created between 2026-12-27 01:21 UTC and 2026-12-27 02:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-27T02-20-21-677844Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-27 01:51:28 | [hush-sms/sdk](https://www.nuget.org/packages/hush-sms%2Fsdk) | v0.1.0 |  | Hush SMS API client for PHP |
| 2026-12-27 01:56:36 | [dynamikasolucoesweb/laravel-utilitarios](https://www.nuget.org/packages/dynamikasolucoesweb%2Flaravel-utilitarios) | v1.0.0 | Dynamika Soluções Web | Utilitários brasileiros para sistemas Laravel: datas, limpeza de HTML, busca se… |
| 2026-12-27 02:00:23 | [openmage/composer-config-reader](https://www.nuget.org/packages/openmage%2Fcomposer-config-reader) | v4.0.0 | Erin Millard | A light-weight component for reading Composer configuration files. |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
