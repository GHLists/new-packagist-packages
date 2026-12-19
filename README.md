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

## Latest list — 2026-12-19 08:20 UTC

New packages created between 2026-12-19 07:21 UTC and 2026-12-19 08:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-19T08-20-42-818579Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-19 07:38:07 | [lionsmantle/heartbeat](https://www.nuget.org/packages/lionsmantle%2Fheartbeat) | v0.1.0 | LionsMantle | A SaloonPHP SDK for the Heartbeat Chat community API |
| 2026-12-19 07:54:06 | [pierotto/api-platform-utils](https://www.nuget.org/packages/pierotto%2Fapi-platform-utils) | 1.0.0-beta1 | Petr Gala | Symfony bundle with shared helpers for API Platform: typed URI variable, query… |
| 2026-12-19 07:56:23 | [depage/publisher](https://www.nuget.org/packages/depage%2Fpublisher) | v1.0.0 | Frank Hellenkamp | depage-publisher tracks the published state of files and urls and copies files… |
| 2026-12-19 07:57:25 | [danishb01/php-cdac-esign](https://www.nuget.org/packages/danishb01%2Fphp-cdac-esign) | v1.0.0 |  | Framework-agnostic PHP eSign 2.1 (C-DAC e-Hastakshar / NIC eSign Gateway) libra… |
| 2026-12-19 08:09:59 | [prashantbhandari/laravel-nepali-money](https://www.nuget.org/packages/prashantbhandari%2Flaravel-nepali-money) | v0.1.0 | Prashant Bhandari | Format Nepali Rupee (NPR) amounts in Laravel with lakh/crore grouping and Devan… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
