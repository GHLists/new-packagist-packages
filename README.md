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

## Latest list — 2026-12-24 02:19 UTC

New packages created between 2026-12-24 01:19 UTC and 2026-12-24 02:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-24T02-19-10-717089Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-24 01:26:02 | [drengi/php-sdk](https://www.nuget.org/packages/drengi%2Fphp-sdk) | v0.1.0 |  | PHP client for the Drengi v1 API |
| 2026-12-24 01:30:31 | [spaceinvoices/php-sdk](https://www.nuget.org/packages/spaceinvoices%2Fphp-sdk) | v0.1.0 | Space Invoices | Official PHP SDK for the Space Invoices API |
| 2026-12-24 02:15:01 | [eii/filament-pdf-viewer](https://www.nuget.org/packages/eii%2Ffilament-pdf-viewer) | v1.0.0 |  | A reusable PDF viewer for Laravel and Filament applications. |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
