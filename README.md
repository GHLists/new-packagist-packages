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

## Latest list — 2026-12-01 00:22 UTC

New packages created between 2026-11-30 23:19 UTC and 2026-12-01 00:22 UTC.

[Full CSV](data/new-packagist-packages-2026-12-01T00-22-46-50146Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-11-30 23:36:12 | [maxcode/module-store-smtp](https://www.nuget.org/packages/maxcode%2Fmodule-store-smtp) | 1.0.1 |  | EN: Makes the native SMTP settings of Magento 2.4.8+ apply per store view: ever… |
| 2026-11-30 23:38:57 | [easyweek/module-booking](https://www.nuget.org/packages/easyweek%2Fmodule-booking) | 1.0.0 | EasyWeek | EasyWeek online appointment booking for Magento 2: a floating Book now button o… |
| 2026-11-30 23:40:12 | [portrino/database-export-anonymized](https://www.nuget.org/packages/portrino%2Fdatabase-export-anonymized) | 0.1.0 | Axel Böswetter | Anonymized Database Export - Exports the TYPO3 database to stdout like database… |
| 2026-12-01 00:06:38 | [dayal/php-page-router](https://www.nuget.org/packages/dayal%2Fphp-page-router) | v1.0.0 |  | A lightweight PHP file-based page router with configurable section directories. |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
