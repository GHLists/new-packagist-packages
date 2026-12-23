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

## Latest list — 2026-12-23 06:21 UTC

New packages created between 2026-12-23 05:19 UTC and 2026-12-23 06:21 UTC.

[Full CSV](data/new-packagist-packages-2026-12-23T06-21-17-791723Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-23 05:28:30 | [exora/app](https://www.nuget.org/packages/exora%2Fapp) | v1.0.0 |  | Exora application |
| 2026-12-23 05:41:07 | [eugene-erg/assert-container](https://www.nuget.org/packages/eugene-erg%2Fassert-container) | v0.2.0 |  | A container on eugene-erg/assert: services are built from what you give and wha… |
| 2026-12-23 05:52:32 | [itmosoft/laravel-support-center](https://www.nuget.org/packages/itmosoft%2Flaravel-support-center) | v0.1.1 |  | Reusable Laravel support center with customer and guest tickets, agent workflow… |
| 2026-12-23 06:14:01 | [asciito/facturama](https://www.nuget.org/packages/asciito%2Ffacturama) | v1.0.0 |  | A typed PHP client for the Facturama Multiemisor API (CFDI 4.0) over the HTTP c… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
