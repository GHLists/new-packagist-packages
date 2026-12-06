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

## Latest list — 2026-12-06 02:19 UTC

New packages created between 2026-12-06 01:20 UTC and 2026-12-06 02:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-06T02-19-46-702474Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-06 01:25:02 | [malisahin89/laravel-demo-mode](https://www.nuget.org/packages/malisahin89%2Flaravel-demo-mode) | v1.0.0 | malisahin89 | Read-only demo mode for Laravel applications |
| 2026-12-06 01:42:13 | [masilia/ibexa-form](https://www.nuget.org/packages/masilia%2Fibexa-form) | 0.1.0-beta.1 | MasiliaLabs | Forms that editors build in the Ibexa 5 admin, as a field of a content: questio… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
