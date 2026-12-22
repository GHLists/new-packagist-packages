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

## Latest list — 2026-12-22 10:20 UTC

New packages created between 2026-12-22 09:19 UTC and 2026-12-22 10:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-22T10-20-29-685003Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-22 09:39:11 | [silvershop-suite/order-notifications](https://www.nuget.org/packages/silvershop-suite%2Forder-notifications) | 1.0.0 | Remy Vaartjes; SilverShop-Sui… | A CMS-editable list of order statuses, each driving one configurable customer (… |
| 2026-12-22 09:40:16 | [samjuk/m2-security-suite](https://www.nuget.org/packages/samjuk%2Fm2-security-suite) | v0.0.2 | Sam James | Security monitoring, change auditing and request controls for Magento 2 |
| 2026-12-22 10:03:57 | [nubos/starterkit](https://www.nuget.org/packages/nubos%2Fstarterkit) | v1.108.0 |  | A Laravel starter kit for multi-tenant business applications. Start with teams,… |
| 2026-12-22 10:06:33 | [new-basalam/php-sdk](https://www.nuget.org/packages/new-basalam%2Fphp-sdk) | v1.2.1 | Basalam Development Team | Basalam PHP SDK for interacting with Basalam API services |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
