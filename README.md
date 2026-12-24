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

## Latest list — 2026-12-24 15:21 UTC

New packages created between 2026-12-24 14:22 UTC and 2026-12-24 15:21 UTC.

[Full CSV](data/new-packagist-packages-2026-12-24T15-21-42-33754Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-24 14:29:56 | [minhloc1806/laravel-vn-payments](https://www.nuget.org/packages/minhloc1806%2Flaravel-vn-payments) | v0.1.0 |  | Thanh toán VNPay và MoMo cho Laravel, có chẩn đoán lỗi sai chữ ký. |
| 2026-12-24 14:31:38 | [diepxuan/laravel-catalog](https://www.nuget.org/packages/diepxuan%2Flaravel-catalog) | 3.7.7 | Tran Ngoc Duc | Catalog package for DXPanel |
| 2026-12-24 14:44:49 | [0x15b3f/laravel-egypt-payments](https://www.nuget.org/packages/0x15b3f%2Flaravel-egypt-payments) | v1.0.0 | Ismail Mohamed | One Laravel API for Egyptian payment gateways: Paymob, Kashier (cards, wallets,… |
| 2026-12-24 15:04:04 | [naqlasehia/naqlaphp-core](https://www.nuget.org/packages/naqlasehia%2Fnaqlaphp-core) | v1.0.2 | Fares Khalid | Core HTTP, database, CORS, localization, and helper library for NaqlaPHP backen… |
| 2026-12-24 15:07:46 | [genie/eloquent-image](https://www.nuget.org/packages/genie%2Feloquent-image) | v1.0.0 |  | Eloquent model integration for image storage and derivatives |
| 2026-12-24 15:16:33 | [scottimariano/laravel-single-session](https://www.nuget.org/packages/scottimariano%2Flaravel-single-session) | v1.0.0 | scottimariano | One active session per user in Laravel: the last login wins, and the displaced… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
