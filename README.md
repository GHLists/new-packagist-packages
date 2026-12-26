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

## Latest list — 2026-12-26 14:19 UTC

New packages created between 2026-12-26 13:23 UTC and 2026-12-26 14:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-26T14-19-03-380913Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-26 13:31:12 | [hiotech/face-detection](https://www.nuget.org/packages/hiotech%2Fface-detection) | v0.1.2 |  | On-device face detection for NativePHP Mobile (ML Kit on Android, Vision on iOS) |
| 2026-12-26 13:38:35 | [divoto/lodestone](https://www.nuget.org/packages/divoto%2Flodestone) | v0.9.0 |  | Laravel's native vector query methods on SQLite, with a universal ingestion pip… |
| 2026-12-26 13:48:07 | [dasta-gmbh/support-export-masker](https://www.nuget.org/packages/dasta-gmbh%2Fsupport-export-masker) | v0.1.0 | DASTA GmbH | Mask email and ticket fields in a three-column support CSV while preserving num… |
| 2026-12-26 13:54:22 | [kramkit/module-delivery-date](https://www.nuget.org/packages/kramkit%2Fmodule-delivery-date) | v1.0.0 |  | Store-local delivery dates, time windows and capacity checks for Magento 2 |
| 2026-12-26 14:03:26 | [wwwision/dcb-eventstore-http-server](https://www.nuget.org/packages/wwwision%2Fdcb-eventstore-http-server) | 0.1.0 | Bastian Waidelich | PSR-15 request handler that offers any wwwision/dcb-eventstore via the DCB HTTP… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
