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

## Latest list — 2026-12-18 13:19 UTC

New packages created between 2026-12-18 12:20 UTC and 2026-12-18 13:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-18T13-19-14-447044Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-18 12:23:19 | [omroepgelderland/database](https://www.nuget.org/packages/omroepgelderland%2Fdatabase) | 0.1.1 | Remy Glaser | SQL helpers with explicit result mapping for Doctrine DBAL |
| 2026-12-18 12:26:35 | [eugeneerg/preparer-assert](https://www.nuget.org/packages/eugeneerg%2Fpreparer-assert) | 0.1.0 | EugeneErg | Rows of eugeneerg/preparer as objects, built and checked by eugene-erg/assert |
| 2026-12-18 12:28:22 | [tinect/storefront-login-methods](https://www.nuget.org/packages/tinect%2Fstorefront-login-methods) | 1.1.0 | tinect; Kraftware | Customer login methods for the Shopware 6 storefront: passkeys (WebAuthn), soci… |
| 2026-12-18 12:30:23 | [helgesverre/highlighter](https://www.nuget.org/packages/helgesverre%2Fhighlighter) | v0.1.0 | Helge Sverre | A clean, extensible, pluggable and fast syntax highlighter for PHP 8.5 with swa… |
| 2026-12-18 12:42:36 | [mage2expert/hyva-compat-coupon-suggestions](https://www.nuget.org/packages/mage2expert%2Fhyva-compat-coupon-suggestions) | 1.0.0 | Magento Expert | Hyvä Theme compatibility module for Mage2Expert Coupon Suggestions (mage2expert… |
| 2026-12-18 12:53:36 | [alixcan/laravel-sap-models](https://www.nuget.org/packages/alixcan%2Flaravel-sap-models) | v0.1.0 | alixcan | Read-only Eloquent models for SAP Business One tables, published by category |
| 2026-12-18 12:54:03 | [mage2expert/hyva-compat-recent-sales](https://www.nuget.org/packages/mage2expert%2Fhyva-compat-recent-sales) | 1.0.0 | Magento Expert | Hyvä Theme compatibility module for Mage2Expert Recent Sales Notification (mage… |
| 2026-12-18 13:00:40 | [mage2expert/hyva-compat-coupon-generator](https://www.nuget.org/packages/mage2expert%2Fhyva-compat-coupon-generator) | 1.0.0 | Magento Expert | Hyvä Theme compatibility module for Mage2Expert Coupon Code Generator (mage2exp… |
| 2026-12-18 13:14:51 | [mage2expert/hyva-compat-product-spin](https://www.nuget.org/packages/mage2expert%2Fhyva-compat-product-spin) | 1.0.0 | Magento Expert | Hyvä Theme compatibility module for Mage2Expert 360 Product Viewer (mage2expert… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
