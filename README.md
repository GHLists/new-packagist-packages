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

## Latest list — 2026-12-21 09:22 UTC

New packages created between 2026-12-21 08:21 UTC and 2026-12-21 09:22 UTC.

[Full CSV](data/new-packagist-packages-2026-12-21T09-22-07-626323Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-21 08:29:53 | [sho-sho-cloud/module-cloudflare-apo](https://www.nuget.org/packages/sho-sho-cloud%2Fmodule-cloudflare-apo) | v0.3.0 |  | Cloudflare Workers edge page cache for Magento 2 with customer-group vary bucke… |
| 2026-12-21 08:41:50 | [alibabacloud/promotion](https://www.nuget.org/packages/alibabacloud%2Fpromotion) | 1.8.2354 | Alibaba Cloud SDK | Alibaba Cloud Promotion SDK for PHP |
| 2026-12-21 08:56:03 | [webflare/shopware-demo-fixtures](https://www.nuget.org/packages/webflare%2Fshopware-demo-fixtures) | 1.0.0 | Webflare | Deterministic demo products, categories, media and CMS layouts for Shopware 6.7. |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
