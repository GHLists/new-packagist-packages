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

## Latest list — 2026-12-23 08:21 UTC

New packages created between 2026-12-23 07:23 UTC and 2026-12-23 08:21 UTC.

[Full CSV](data/new-packagist-packages-2026-12-23T08-21-35-686076Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-23 07:52:26 | [tobento/service-order](https://www.nuget.org/packages/tobento%2Fservice-order) | 2.0 | Tobias Strub | Order (commerce) service for PHP applications. |
| 2026-12-23 08:11:26 | [concept24/freeform-preview](https://www.nuget.org/packages/concept24%2Ffreeform-preview) | 1.0.0 |  | Laravel Nova field: live preview + AI edit chat for freeform blockText bands |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
