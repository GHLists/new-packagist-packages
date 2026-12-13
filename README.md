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

## Latest list — 2026-12-13 03:18 UTC

New packages created between 2026-12-13 02:20 UTC and 2026-12-13 03:18 UTC.

[Full CSV](data/new-packagist-packages-2026-12-13T03-18-54-039865Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-13 02:32:51 | [xoops/seeder](https://www.nuget.org/packages/xoops%2Fseeder) | v0.5.0-alpha.1 |  | Deterministic sample datasets for disposable XOOPS 2.7 installations |
| 2026-12-13 02:51:07 | [codemode/codemode](https://www.nuget.org/packages/codemode%2Fcodemode) | v0.1.0 |  | Code mode contract version 1: the interfaces, value classes and helpers that ev… |
| 2026-12-13 02:51:14 | [keitaoouchi/firestore-opentelemetry](https://www.nuget.org/packages/keitaoouchi%2Ffirestore-opentelemetry) | v0.1.0 |  | OpenTelemetry auto-instrumentation for the Google Cloud Firestore PHP client |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
