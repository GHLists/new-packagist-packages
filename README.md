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

## Latest list — 2026-12-24 13:22 UTC

New packages created between 2026-12-24 12:21 UTC and 2026-12-24 13:22 UTC.

[Full CSV](data/new-packagist-packages-2026-12-24T13-22-16-953111Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-24 12:37:37 | [diepxuan/laravel-catalog](https://www.nuget.org/packages/diepxuan%2Flaravel-catalog) | 3.7.1 | Tran Ngoc Duc | Catalog package for DXPanel |
| 2026-12-24 12:50:05 | [doppar/cynosure](https://www.nuget.org/packages/doppar%2Fcynosure) | v4.0.0 | Mahedi Hasan | A live dashboard for Doppar queues, with graphs, failed job retries, worker con… |
| 2026-12-24 12:52:59 | [exactplaces/php-sdk](https://www.nuget.org/packages/exactplaces%2Fphp-sdk) | v1.0.0 | Marsel Nenaj | Zero-dependency strict PHP 8.1+ SDK for the ExactPlaces v2 Geocoding, Address V… |
| 2026-12-24 12:53:15 | [exactplaces/shopware6-checkout](https://www.nuget.org/packages/exactplaces%2Fshopware6-checkout) | 1.0.0 | Marsel Nenaj | Official-style Shopware 6 starter plugin for ExactPlaces checkout address valid… |
| 2026-12-24 12:54:46 | [alexandrebulete/ddd-payment-bundle](https://www.nuget.org/packages/alexandrebulete%2Fddd-payment-bundle) | 1.0.0 | Alexandre Bulete | Online payment as a reusable DDD Bounded Context: a hosted checkout page opened… |
| 2026-12-24 13:01:33 | [zawenpay/zawenpay-php](https://www.nuget.org/packages/zawenpay%2Fzawenpay-php) | v0.1.0 |  | SDK serveur PHP pour l'API ZawenPay : paiements, webhooks signés, aucune dépend… |
| 2026-12-24 13:06:04 | [zip-fa/posthog-php](https://www.nuget.org/packages/zip-fa%2Fposthog-php) | 4.33.3.1 | PostHog <engineering@posthog.… | PostHog PHP Library |
| 2026-12-24 13:14:58 | [mohmad-dev/laravel-arabic-invoices](https://www.nuget.org/packages/mohmad-dev%2Flaravel-arabic-invoices) | v1.0.0 | mohmad-dev | RTL Arabic HTML invoice renderer and ZATCA Phase 1 TLV QR encoder/decoder for L… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
