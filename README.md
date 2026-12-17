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

## Latest list — 2026-12-17 04:20 UTC

New packages created between 2026-12-17 03:22 UTC and 2026-12-17 04:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-17T04-20-32-22156Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-17 03:23:07 | [crawlora/aliexpress](https://www.nuget.org/packages/crawlora%2Faliexpress) | v0.1.0 |  | PHP client for Crawlora's hosted AliExpress API. Access product search, search… |
| 2026-12-17 03:23:07 | [crawlora/costco](https://www.nuget.org/packages/crawlora%2Fcostco) | v0.1.0 |  | PHP client for Crawlora's hosted Costco API. Access product search, category di… |
| 2026-12-17 03:32:18 | [adachsoft/pay-per-call-event-ledger](https://www.nuget.org/packages/adachsoft%2Fpay-per-call-event-ledger) | v0.1.0 | Arkadiusz Adach | Append-only event ledger integration for settled pay-per-call receipts and exac… |
| 2026-12-17 03:38:29 | [adachsoft/codegen-php-repository-json](https://www.nuget.org/packages/adachsoft%2Fcodegen-php-repository-json) | v0.1.0 | Arkadiusz Adach | Generates JSON-file repository packages from validated domain models. |
| 2026-12-17 03:50:18 | [lenorix/laravel-data-erasure](https://www.nuget.org/packages/lenorix%2Flaravel-data-erasure) | v0.1.0 | Jesus Hernandez | Data erasure for Laravel PHP. Support for data deletion, custom anonymization a… |
| 2026-12-17 03:52:43 | [cnhuzige/php-emqx-client](https://www.nuget.org/packages/cnhuzige%2Fphp-emqx-client) | v1.0.1 | cnhuzige | EMQX 5.x REST API client for PHP: clients, subscriptions, publish, nodes, stats… |
| 2026-12-17 04:07:20 | [sliqr/sdk](https://www.nuget.org/packages/sliqr%2Fsdk) | v0.1.0 | SLIMAT SARL | SDK PHP de l'API SliQR CODE : QR codes, liens courts, analyse de liens (Bouclie… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
