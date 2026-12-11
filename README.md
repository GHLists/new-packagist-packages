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

## Latest list — 2026-12-11 05:19 UTC

New packages created between 2026-12-11 04:19 UTC and 2026-12-11 05:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-11T05-19-57-754582Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-11 04:29:58 | [diepxuan/laravel-catalog](https://www.nuget.org/packages/diepxuan%2Flaravel-catalog) | 3.1.8 | Tran Ngoc Duc | Catalog package for DXPanel |
| 2026-12-11 04:35:02 | [adems/dapur-ai](https://www.nuget.org/packages/adems%2Fdapur-ai) | 1.0.0 | Ade M Saragih | Modul AI untuk Dapur AdeMS: mesin AI yang bisa diganti (mati, layanan, lokal),… |
| 2026-12-11 04:35:23 | [adachsoft/payment-stripe](https://www.nuget.org/packages/adachsoft%2Fpayment-stripe) | v0.1.0 | Arkadiusz Adach | Stripe payment gateway integration for AdachSoft payment contracts. |
| 2026-12-11 05:03:30 | [moladoust/laravel-sms-fake](https://www.nuget.org/packages/moladoust%2Flaravel-sms-fake) | v1.0.0 |  | A Laravel package for faking SMS messages in automated tests. |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
