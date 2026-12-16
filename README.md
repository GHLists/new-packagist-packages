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

## Latest list — 2026-12-16 18:20 UTC

New packages created between 2026-12-16 17:19 UTC and 2026-12-16 18:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-16T18-20-31-480081Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-16 17:32:35 | [gordeevpro/filament-icon-picker](https://www.nuget.org/packages/gordeevpro%2Ffilament-icon-picker) | v1.0.0 | Gordeev.Pro | Searchable icon picker for Filament. |
| 2026-12-16 17:34:56 | [profmugomes/mgformvalidation](https://www.nuget.org/packages/profmugomes%2Fmgformvalidation) | 1.0.2 | Murilo Gomes |  |
| 2026-12-16 17:46:27 | [ruvelo/laravel-qrcode](https://www.nuget.org/packages/ruvelo%2Flaravel-qrcode) | v1.0.0 | François Bultez | QR codes for Laravel: a drop-in successor to simplesoftwareio/simple-qrcode on… |
| 2026-12-16 17:55:00 | [mobilestores/sdk-php-mercadopago](https://www.nuget.org/packages/mobilestores%2Fsdk-php-mercadopago) | v1.0.0 | Weslley Ceresa | SDK das APIs Mercado Pago (OAuth 2.0 e contas vinculadas) |
| 2026-12-16 17:55:06 | [lotvane/vehicle-dealer-marketplace-hyva](https://www.nuget.org/packages/lotvane%2Fvehicle-dealer-marketplace-hyva) | 1.0.0 | Lotvane | Hyvä storefront compatibility for Vehicle Dealer Marketplace (Lotvane): dealer… |
| 2026-12-16 18:16:07 | [kariricode/webhook](https://www.nuget.org/packages/kariricode%2Fwebhook) | v1.0.0 | Walmir Silva | Webhooks for KaririCode on the Standard Webhooks contract: v1 HMAC-SHA256 signi… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
