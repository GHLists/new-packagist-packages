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

## Latest list — 2026-12-18 05:21 UTC

New packages created between 2026-12-18 04:19 UTC and 2026-12-18 05:21 UTC.

[Full CSV](data/new-packagist-packages-2026-12-18T05-21-58-841884Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-18 04:22:44 | [fitriadin/bankhook](https://www.nuget.org/packages/fitriadin%2Fbankhook) | v0.1.0 | Ade Fitriadin | Normalize Indonesian bank payment callbacks (SNAP BI) into one event shape. Fra… |
| 2026-12-18 04:23:09 | [mage2expert/hyva-compat-free-gift](https://www.nuget.org/packages/mage2expert%2Fhyva-compat-free-gift) | 1.0.0 | Magento Expert | Hyvä Theme compatibility module for Mage2Expert Free Gift (mage2expert/module-f… |
| 2026-12-18 04:24:59 | [iamtashanto/bd-geo-info-laravel](https://www.nuget.org/packages/iamtashanto%2Fbd-geo-info-laravel) | v1.0.1 | TA Shanto | Offline Bangladesh geography, addresses, postal codes and bilingual location se… |
| 2026-12-18 04:33:22 | [mage2expert/hyva-compat-quick-order](https://www.nuget.org/packages/mage2expert%2Fhyva-compat-quick-order) | 1.0.0 | Magento Expert | Hyvä Theme compatibility module for Mage2Expert Quick Order (mage2expert/module… |
| 2026-12-18 04:43:34 | [mage2expert/hyva-compat-live-chat](https://www.nuget.org/packages/mage2expert%2Fhyva-compat-live-chat) | 1.0.0 | Magento Expert | Hyvä Theme compatibility module for Mage2Expert Live Chat (mage2expert/module-l… |
| 2026-12-18 04:48:01 | [anhtuank7c/vietqr](https://www.nuget.org/packages/anhtuank7c%2Fvietqr) | v1.0.2 | Tuan Nguyen | Generate VietQR (NAPAS 247) payment QR codes offline in Laravel: EMVCo payload,… |
| 2026-12-18 05:02:25 | [randikama/laravel-production-audit](https://www.nuget.org/packages/randikama%2Flaravel-production-audit) | v0.1.1 | Randika Wimalawardhana | Audit a Laravel application for production readiness. |
| 2026-12-18 05:10:06 | [mage2expert/hyva-compat-save-cart](https://www.nuget.org/packages/mage2expert%2Fhyva-compat-save-cart) | 1.0.1 | Magento Expert | Hyvä Theme compatibility module for Mage2Expert Save Cart (mage2expert/module-s… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
