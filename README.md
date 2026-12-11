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

## Latest list — 2026-12-11 09:20 UTC

New packages created between 2026-12-11 08:20 UTC and 2026-12-11 09:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-11T09-20-27-280526Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-11 08:21:50 | [myflash-project/import-kit](https://www.nuget.org/packages/myflash-project%2Fimport-kit) | v0.2.0 | MyFlash | Reusable, storage-agnostic import engine for Laravel. |
| 2026-12-11 08:51:13 | [stackealabs/avisa-php](https://www.nuget.org/packages/stackealabs%2Favisa-php) | v0.1.0 | Stackea Labs | SDK de PHP para la API de Avisa (Stackea Labs): eventos de negocio a conversaci… |
| 2026-12-11 08:52:01 | [myflash-project/barcode-kit](https://www.nuget.org/packages/myflash-project%2Fbarcode-kit) | v0.1.0 | MyFlash | Framework-agnostic QR code and barcode SVG generator for PHP. |
| 2026-12-11 08:54:06 | [klsoft/yii3-cms-demo-data](https://www.nuget.org/packages/klsoft%2Fyii3-cms-demo-data) | 1.0.0 |  | This package provides demo data for the Yii3 CMS |
| 2026-12-11 09:01:35 | [loamhill/api-php-sdk](https://www.nuget.org/packages/loamhill%2Fapi-php-sdk) | v1.0.2 |  | PHP SDK for the Loamhill crypto payment API |
| 2026-12-11 09:02:41 | [myflash-project/label-kit](https://www.nuget.org/packages/myflash-project%2Flabel-kit) | v0.1.0 | MyFlash | Framework-agnostic A4 label sheet layout, SVG preview, and PDF renderer for PHP. |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
