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

## Latest list — 2026-12-19 13:22 UTC

New packages created between 2026-12-19 12:22 UTC and 2026-12-19 13:22 UTC.

[Full CSV](data/new-packagist-packages-2026-12-19T13-22-25-003709Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-19 12:47:56 | [survos/a2ui](https://www.nuget.org/packages/survos%2Fa2ui) | 2.47.32 |  | Parse a bounded A2UI 1.0 form and resolve its action in PHP. |
| 2026-12-19 12:50:30 | [arbp/laravel-crud](https://www.nuget.org/packages/arbp%2Flaravel-crud) | v1.0.1 |  | Reusable menu components and feature generator commands for Laravel. |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
