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

## Latest list — 2026-12-29 23:19 UTC

New packages created between 2026-12-29 22:20 UTC and 2026-12-29 23:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-29T23-19-44-181132Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-29 22:20:50 | [diepxuan/laravel-catalog](https://www.nuget.org/packages/diepxuan%2Flaravel-catalog) | 4.2.5 | Tran Ngoc Duc | Catalog package for DXPanel |
| 2026-12-29 22:26:31 | [mercator/wn-messaging-plugin](https://www.nuget.org/packages/mercator%2Fwn-messaging-plugin) | 00.50.01 | Helmut Kaufmann | Send messages by Telegram, ntfy or Web Push from Winter CMS |
| 2026-12-29 22:28:45 | [shrinkee/shrinkee-php](https://www.nuget.org/packages/shrinkee%2Fshrinkee-php) | v1.0.0 | Kodee s. r. o. | Official PHP SDK for the Shrinkee image API. Compress, convert, and resize imag… |
| 2026-12-29 22:40:34 | [infrangible/m2-catalog-product-price-discount](https://www.nuget.org/packages/infrangible%2Fm2-catalog-product-price-discount) | 1.0.0 | Andreas Knollmann | Shows how much customers save next to reduced prices, as amount and in percent,… |
| 2026-12-29 22:44:41 | [atendwa/filament-theme-summit](https://www.nuget.org/packages/atendwa%2Ffilament-theme-summit) | v1.0.0 | Anthony Tendwa | A Filament theme: one night-blue panel of figures over calm white cards, in lig… |
| 2026-12-29 22:44:44 | [atendwa/filament-theme-harbour](https://www.nuget.org/packages/atendwa%2Ffilament-theme-harbour) | v1.0.0 | Anthony Tendwa | A Filament theme: a deep frame around soft, rounded cards and pill buttons, in… |
| 2026-12-29 22:44:47 | [atendwa/filament-theme-abacus](https://www.nuget.org/packages/atendwa%2Ffilament-theme-abacus) | v1.0.0 | Anthony Tendwa | A Filament theme: a calm page for reading figures, with quiet column names, cle… |
| 2026-12-29 22:44:50 | [atendwa/filament-theme-codebook](https://www.nuget.org/packages/atendwa%2Ffilament-theme-codebook) | v1.0.0 | Anthony Tendwa | A Filament theme: white sheets on squared paper with a highlighter, like a good… |
| 2026-12-29 22:50:04 | [zupolgec/laravel-bloodpdf](https://www.nuget.org/packages/zupolgec%2Flaravel-bloodpdf) | v0.1.0 | Mattia Trapani | BloodPDF driver for Spatie Laravel PDF: fast PDFs from Blade, without Node.js o… |
| 2026-12-29 22:50:10 | [frgl/sdk](https://www.nuget.org/packages/frgl%2Fsdk) | v1.0.0 |  | PHP client for Frgl Accounts. Create sales invoices, record payments and downlo… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
