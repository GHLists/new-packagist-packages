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

## Latest list — 2026-12-04 08:21 UTC

New packages created between 2026-12-04 07:22 UTC and 2026-12-04 08:21 UTC.

[Full CSV](data/new-packagist-packages-2026-12-04T08-21-15-075369Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-04 07:24:06 | [mu7ic/laravel-smartcaptcha](https://www.nuget.org/packages/mu7ic%2Flaravel-smartcaptcha) | v1.0.0 | Mu7ic | Yandex SmartCaptcha for Laravel: a validation rule, a Blade widget component an… |
| 2026-12-04 07:28:27 | [payone-gmbh/commerce-platform-magento-2](https://www.nuget.org/packages/payone-gmbh%2Fcommerce-platform-magento-2) | 1.0.0 |  | PAYONE Commerce Platform payment integration for Magento 2 |
| 2026-12-04 07:56:39 | [cyan-wings/laravel-jwt-auth](https://www.nuget.org/packages/cyan-wings%2Flaravel-jwt-auth) | v0.1.0 | cyan-wings | Dual-token (access + refresh) JWT authentication for Laravel with rotation, rev… |
| 2026-12-04 07:59:51 | [wingletplatform/auth-client](https://www.nuget.org/packages/wingletplatform%2Fauth-client) | v0.1.0 |  | Typed server-side client for Winglet.Auth authorization snapshots. |
| 2026-12-04 07:59:51 | [wingletplatform/client](https://www.nuget.org/packages/wingletplatform%2Fclient) | v0.1.0 |  | Generic HTTP client infrastructure for Winglet and compatible microservices. |
| 2026-12-04 07:59:51 | [wingletplatform/identity-client](https://www.nuget.org/packages/wingletplatform%2Fidentity-client) | v0.1.0 | Eventteri Oy | PHP client for the supported Winglet Identity session and registration operatio… |
| 2026-12-04 08:06:35 | [jamsrpay/jamsrpay-php](https://www.nuget.org/packages/jamsrpay%2Fjamsrpay-php) | v0.1.0 | JamsrPay | Official zero-dependency PHP SDK for the JamsrPay cryptocurrency payment gatewa… |
| 2026-12-04 08:09:48 | [ziraphp/orm](https://www.nuget.org/packages/ziraphp%2Form) | v0.1.0 | Subhash | PDO database layer for ZiraPHP: connections with read replicas, query builder,… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
