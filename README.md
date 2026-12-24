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

## Latest list — 2026-12-24 20:20 UTC

New packages created between 2026-12-24 19:22 UTC and 2026-12-24 20:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-24T20-20-14-73101Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-24 19:23:07 | [tronergy/tronergy-php](https://www.nuget.org/packages/tronergy%2Ftronergy-php) | v1.0.1 | Tronergy | TRON energy API client: rent energy before a USDT (TRC-20) transfer, or send US… |
| 2026-12-24 19:23:28 | [diepxuan/laravel-catalog](https://www.nuget.org/packages/diepxuan%2Flaravel-catalog) | 3.9.1 | Tran Ngoc Duc | Catalog package for DXPanel |
| 2026-12-24 19:32:46 | [eugene-erg/assert-sync](https://www.nuget.org/packages/eugene-erg%2Fassert-sync) | v0.1.0 |  | Checks the arguments of eugene-erg/sync by the attributes of eugene-erg/assert,… |
| 2026-12-24 19:43:41 | [pishift/chebeka-php](https://www.nuget.org/packages/pishift%2Fchebeka-php) | v0.1.0 |  | PHP client for the Chebeka API: accept Bankily, Sedad, BimBank and BCI Pay in M… |
| 2026-12-24 19:43:51 | [pishift/chebeka-laravel](https://www.nuget.org/packages/pishift%2Fchebeka-laravel) | v0.1.0 |  | Laravel integration for Chebeka: config, facade and a signed webhook route that… |
| 2026-12-24 19:49:12 | [kramkit/module-shipping-payment-restrictions](https://www.nuget.org/packages/kramkit%2Fmodule-shipping-payment-restrictions) | v2.1.0 |  | Shipping and payment restrictions with a checkout simulator and versioned rules… |
| 2026-12-24 20:10:27 | [gouveatech/notifications](https://www.nuget.org/packages/gouveatech%2Fnotifications) | v0.1.0 | Angelo Gouvea | Multichannel, tenant-isolated notifications for PHP: email, in-app inbox, signe… |
| 2026-12-24 20:15:46 | [leuyim/ifmup](https://www.nuget.org/packages/leuyim%2Fifmup) | v4.0.1 | Oliver Leuyim Angel | Security-hardened file manager & resumable chunked media uploader for TinyMCE 7… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
