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

## Latest list — 2026-12-06 05:22 UTC

New packages created between 2026-12-06 04:19 UTC and 2026-12-06 05:22 UTC.

[Full CSV](data/new-packagist-packages-2026-12-06T05-22-38-142412Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-06 04:47:06 | [paypossible/sdk](https://www.nuget.org/packages/paypossible%2Fsdk) | v0.1.0 | PayPossible, Inc. | PHP client for the PayPossible V2 API. |
| 2026-12-06 05:03:57 | [loyaltte/magento2-module](https://www.nuget.org/packages/loyaltte%2Fmagento2-module) | 0.1.0 |  | Loyaltte for Magento 2: records orders as loyalty bills and credit memos as ret… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
