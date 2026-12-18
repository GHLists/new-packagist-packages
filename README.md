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

## Latest list — 2026-12-18 06:21 UTC

New packages created between 2026-12-18 05:21 UTC and 2026-12-18 06:21 UTC.

[Full CSV](data/new-packagist-packages-2026-12-18T06-21-28-611019Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-18 05:25:04 | [mage2expert/hyva-compat-int-telephone](https://www.nuget.org/packages/mage2expert%2Fhyva-compat-int-telephone) | 1.0.0 | Magento Expert | Hyvä Theme compatibility module for Mage2Expert International Telephone Input (… |
| 2026-12-18 05:37:42 | [mage2expert/hyva-compat-quantity-control](https://www.nuget.org/packages/mage2expert%2Fhyva-compat-quantity-control) | 1.0.0 | Magento Expert | Hyvä Theme compatibility module for Mage2Expert Quantity Control (mage2expert/m… |
| 2026-12-18 06:01:16 | [nityanand-dev/php-api-cache](https://www.nuget.org/packages/nityanand-dev%2Fphp-api-cache) | v1.0.0 | Nityanand | Small PHP file cache for slow or rate-limited APIs, with a safe fallback when t… |
| 2026-12-18 06:01:16 | [nityanand-dev/razorpay-php-mini](https://www.nuget.org/packages/nityanand-dev%2Frazorpay-php-mini) | v0.1.0 | Nityanand | Accept Razorpay payments in plain PHP: orders, payment verification and webhook… |
| 2026-12-18 06:04:45 | [mage2expert/hyva-compat-multi-wishlist](https://www.nuget.org/packages/mage2expert%2Fhyva-compat-multi-wishlist) | 1.0.0 | Magento Expert | Hyvä Theme compatibility module for Mage2Expert Multiple Wishlists (mage2expert… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
