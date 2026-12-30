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

## Latest list — 2026-12-30 11:21 UTC

New packages created between 2026-12-30 10:18 UTC and 2026-12-30 11:21 UTC.

[Full CSV](data/new-packagist-packages-2026-12-30T11-21-51-515303Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-30 10:20:06 | [yc-sdk/yc-sdk](https://www.nuget.org/packages/yc-sdk%2Fyc-sdk) | v0.1.0 |  | Evergreen Yandex Cloud SDK for PHP, generated from yandex-cloud/cloudapi |
| 2026-12-30 10:31:36 | [xfudox/laravel-static-data-object](https://www.nuget.org/packages/xfudox%2Flaravel-static-data-object) | 1.0.0 |  | Static data object package for Laravel. |
| 2026-12-30 10:35:15 | [m4dev/shamcash-laravel](https://www.nuget.org/packages/m4dev%2Fshamcash-laravel) | 1.0.2 |  | Laravel integration for ShamCash E-Payment API v1.0.0 |
| 2026-12-30 10:35:40 | [vanchisto/php-data-validation](https://www.nuget.org/packages/vanchisto%2Fphp-data-validation) | 1.0.0 | Ivan Chistyakov | Vanchisto PHP Data Validation |
| 2026-12-30 10:41:58 | [generoi/gds-product-feeds](https://www.nuget.org/packages/generoi%2Fgds-product-feeds) | v0.1.1 | Genero | Google Merchant Center and Meta catalog feeds for WooCommerce, extendable per s… |
| 2026-12-30 10:44:27 | [automatio/backpack-automatio](https://www.nuget.org/packages/automatio%2Fbackpack-automatio) | v1.0.0 | Automatio | A research operation for Backpack for Laravel: ask the Automatio agent about an… |
| 2026-12-30 10:46:32 | [metrion/metrion-php](https://www.nuget.org/packages/metrion%2Fmetrion-php) | v0.1.0 |  | Metrion server SDK for PHP: orders, identity, hashing and the same-origin relay… |
| 2026-12-30 11:03:36 | [infrangible/m2-order-cancel-unpaid](https://www.nuget.org/packages/infrangible%2Fm2-order-cancel-unpaid) | 1.0.0 | Andreas Knollmann | Cancels unpaid orders after a waiting time that can be set for every payment me… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
