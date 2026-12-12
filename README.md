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

## Latest list — 2026-12-12 14:18 UTC

New packages created between 2026-12-12 13:20 UTC and 2026-12-12 14:18 UTC.

[Full CSV](data/new-packagist-packages-2026-12-12T14-18-42-095791Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-12 13:31:15 | [erighetto/comuni-italiani-php](https://www.nuget.org/packages/erighetto%2Fcomuni-italiani-php) | v1.0.2 |  | Repository PHP dei comuni italiani basato sui dati ufficiali ISTAT |
| 2026-12-12 14:03:17 | [rabbybubun/laravel-shared-hosting](https://www.nuget.org/packages/rabbybubun%2Flaravel-shared-hosting) | v0.1.0 | Md. Rabby Islam | Production tools for running Laravel on shared hosting: release zip builder, cr… |
| 2026-12-12 14:03:36 | [rabbybubun/filament-pos-theme](https://www.nuget.org/packages/rabbybubun%2Ffilament-pos-theme) | v0.1.0 | Md. Rabby Islam | Dense, print-ready POS/CRM theme for Filament — compact tables, sidebar & topba… |
| 2026-12-12 14:10:41 | [rabbybubun/filament-gdpr-requests](https://www.nuget.org/packages/rabbybubun%2Ffilament-gdpr-requests) | v0.1.0 | Md. Rabby Islam | GDPR data export and erasure requests for Laravel, with an optional Filament ad… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
