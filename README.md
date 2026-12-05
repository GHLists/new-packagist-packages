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

## Latest list — 2026-12-05 18:22 UTC

New packages created between 2026-12-05 17:21 UTC and 2026-12-05 18:22 UTC.

[Full CSV](data/new-packagist-packages-2026-12-05T18-22-42-962678Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-05 17:33:34 | [ssjowowo/filament-report-suite](https://www.nuget.org/packages/ssjowowo%2Ffilament-report-suite) | v1.0.0 |  | Report builder for Filament: build tabular, grouped, pivot and chart reports fr… |
| 2026-12-05 17:42:28 | [mitinsany/routeros-client](https://www.nuget.org/packages/mitinsany%2Frouteros-client) | v14.0.0 |  | MikroTik RouterOS API client |
| 2026-12-05 17:55:25 | [ppid-tecnologia/sdk](https://www.nuget.org/packages/ppid-tecnologia%2Fsdk) | v0.2.0 |  | SDK de servidor da PPID para PHP: token, idempotência, retentativa, dossiês, bi… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
