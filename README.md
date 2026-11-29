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

## Latest list — 2026-11-29 07:21 UTC

New packages created between 2026-11-29 06:21 UTC and 2026-11-29 07:21 UTC.

[Full CSV](data/new-packagist-packages-2026-11-29T07-21-50-632569Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-11-29 06:32:22 | [nishtman/laravel-insights](https://www.nuget.org/packages/nishtman%2Flaravel-insights) | v1.0.0 | Mohsen Mirhosseini | A reusable Laravel analytics integration package for multiple websites and prov… |
| 2026-11-29 06:55:50 | [openreceive/magento2-engine](https://www.nuget.org/packages/openreceive%2Fmagento2-engine) | v0.6.4 |  | The OpenReceive PHP engine, prefixed for Magento: Bitcoin Lightning payments wi… |
| 2026-11-29 06:56:11 | [openreceive/magento2-module](https://www.nuget.org/packages/openreceive%2Fmagento2-module) | v0.6.4 |  | Accept Bitcoin Lightning payments in Magento Open Source with your own wallet a… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
