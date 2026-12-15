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

## Latest list — 2026-12-15 13:22 UTC

New packages created between 2026-12-15 12:21 UTC and 2026-12-15 13:22 UTC.

[Full CSV](data/new-packagist-packages-2026-12-15T13-22-52-389806Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-15 12:23:27 | [paymos/contao-paymos-bundle](https://www.nuget.org/packages/paymos%2Fcontao-paymos-bundle) | v1.0.0 | Paymos Labs | Official Contao 5 bundle for Paymos crypto payments — Merchant API v1 HMAC-SHA2… |
| 2026-12-15 12:28:47 | [studio-variable/kirby-media-library](https://www.nuget.org/packages/studio-variable%2Fkirby-media-library) | v1.4.1 | Studio Variable | A Media area for the Kirby Panel: every file of the site in one table, with its… |
| 2026-12-15 12:45:56 | [krestonbulmar/fakturirane-bg](https://www.nuget.org/packages/krestonbulmar%2Ffakturirane-bg) | v0.1.0 | Kreston Bulmar | PHP SDK for the fakturirane.bg API v2 (personal tokens). |
| 2026-12-15 13:12:30 | [shishov-vitaly/requisites-validator](https://www.nuget.org/packages/shishov-vitaly%2Frequisites-validator) | 1.0.0 | Vitaly Shishov | Валидация реквизитов организаций РФ |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
