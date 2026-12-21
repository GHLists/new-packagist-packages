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

## Latest list — 2026-12-21 08:21 UTC

New packages created between 2026-12-21 07:20 UTC and 2026-12-21 08:21 UTC.

[Full CSV](data/new-packagist-packages-2026-12-21T08-21-08-536894Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-21 07:25:58 | [tobento/service-cart](https://www.nuget.org/packages/tobento%2Fservice-cart) | 2.0 | Tobias Strub | Cart service for PHP applications. |
| 2026-12-21 07:56:15 | [poyeshsoftware/tabular-import](https://www.nuget.org/packages/poyeshsoftware%2Ftabular-import) | v0.2.0 |  | Stream CSV and TSV files in PHP. Rename headers, select output columns and rout… |
| 2026-12-21 08:01:48 | [poyeshsoftware/tabular-totals](https://www.nuget.org/packages/poyeshsoftware%2Ftabular-totals) | v0.2.0 |  | Group PHP iterables by one or more fields. Compute sums, counts, ranges, subtot… |
| 2026-12-21 08:11:36 | [kalel1500/laravel-rich-text](https://www.nuget.org/packages/kalel1500%2Flaravel-rich-text) | v0.1.0-beta.0 | Adrian Canals Csefko | Profile-based rich text HTML sanitization, blank-content validation, and safe B… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
