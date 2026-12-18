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

## Latest list — 2026-12-18 14:23 UTC

New packages created between 2026-12-18 13:19 UTC and 2026-12-18 14:23 UTC.

[Full CSV](data/new-packagist-packages-2026-12-18T14-23-09-000731Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-18 13:35:02 | [gouveatech/persistence](https://www.nuget.org/packages/gouveatech%2Fpersistence) | v0.1.0 | Angelo Gouvea | Persistence integration and database migration tools for the GouveaTech PHP Fra… |
| 2026-12-18 13:38:04 | [enabel/oidc-bundle](https://www.nuget.org/packages/enabel%2Foidc-bundle) | v1.0.0-rc.1 | Damien LAGAE | Native OpenID Connect sign-in for Enabel staff on Symfony: client certificate,… |
| 2026-12-18 13:41:36 | [mage2expert/hyva-compat-config-simple-details](https://www.nuget.org/packages/mage2expert%2Fhyva-compat-config-simple-details) | 1.0.0 | Magento Expert | Hyvä Theme compatibility module for Mage2Expert Configurable Simple Details (ma… |
| 2026-12-18 13:41:46 | [hyva-themes/magento2-api-gaps](https://www.nuget.org/packages/hyva-themes%2Fmagento2-api-gaps) | 0.1.0 | Hyvä Themes B.V. | Installs the Hyvä packages that let an order created through Magento's order AP… |
| 2026-12-18 13:48:39 | [lovra-tech/exchange-rates](https://www.nuget.org/packages/lovra-tech%2Fexchange-rates) | v1.0.0 | Lovra Tech | Official PHP & Laravel client for the Lovra Tech Exchange Rates API - centraliz… |
| 2026-12-18 13:52:43 | [mobilestores/sdk-php-bling](https://www.nuget.org/packages/mobilestores%2Fsdk-php-bling) | v1.0.0 | Weslley Ceresa | Bling API v3 SDK (OAuth 2.0, products, sales orders, contacts and stock) |
| 2026-12-18 13:55:49 | [apicodo/kuma-health](https://www.nuget.org/packages/apicodo%2Fkuma-health) | 1.0.0 |  | Health report for kuma-typo3 monitoring: `typo3 kuma:health --json [--schema]`… |
| 2026-12-18 14:03:25 | [mage2expert/hyva-compat-delivery-date](https://www.nuget.org/packages/mage2expert%2Fhyva-compat-delivery-date) | 1.0.0 | Magento Expert | Hyvä Theme compatibility module for Mage2Expert Delivery Date (mage2expert/modu… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
