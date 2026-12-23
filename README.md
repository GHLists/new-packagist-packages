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

## Latest list — 2026-12-23 10:21 UTC

New packages created between 2026-12-23 09:19 UTC and 2026-12-23 10:21 UTC.

[Full CSV](data/new-packagist-packages-2026-12-23T10-21-47-452148Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-23 09:22:33 | [skrynya/laravel-permissions](https://www.nuget.org/packages/skrynya%2Flaravel-permissions) | 2026.12.1 | Serhii Nekhaienko | Discover PHP permission attributes and synchronize global and organization perm… |
| 2026-12-23 09:35:32 | [dock/sdk](https://www.nuget.org/packages/dock%2Fsdk) | v3.2.1 | Dock Engineering | Official PHP SDK for the Dock API v1: delivery infrastructure for businesses |
| 2026-12-23 09:53:36 | [ttbooking/laravel-opcache](https://www.nuget.org/packages/ttbooking%2Flaravel-opcache) | 4.0.3 | Olav van Schie | PHP OPcache Artisan commands for Laravel. |
| 2026-12-23 09:55:46 | [firstlightui/chunked-recorder](https://www.nuget.org/packages/firstlightui%2Fchunked-recorder) | v1.0.0 |  | Encrypted chunked audio capture and resumable HTTPS uploads for NativePHP Mobil… |
| 2026-12-23 09:58:25 | [kemypay/kemypay-php](https://www.nuget.org/packages/kemypay%2Fkemypay-php) | v0.1.0 | Kemite Group, LLC | Official PHP library for the KemyPay API: accept crypto payments worldwide and… |
| 2026-12-23 10:00:39 | [stijnhau/account-data-bundle](https://www.nuget.org/packages/stijnhau%2Faccount-data-bundle) | v0.1.0 |  | GDPR account data for Symfony apps: a data export built from the Doctrine mappi… |
| 2026-12-23 10:07:36 | [aurosk-star/im-sdk-php](https://www.nuget.org/packages/aurosk-star%2Fim-sdk-php) | 1.0.0 | aurosk-star | Server-side SDK for the aurosk-IM server API (/api/im/v1) |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
