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

## Latest list — 2026-12-27 14:21 UTC

New packages created between 2026-12-27 13:22 UTC and 2026-12-27 14:21 UTC.

[Full CSV](data/new-packagist-packages-2026-12-27T14-21-53-879834Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-27 13:23:30 | [dpi/clearurls-php](https://www.nuget.org/packages/dpi%2Fclearurls-php) | v20261227.1 |  | High-performance PHP library for removing tracking parameters from URLs using C… |
| 2026-12-27 13:25:59 | [karabella/laravel-sms4b](https://www.nuget.org/packages/karabella%2Flaravel-sms4b) | v1.0.0 | Karabella | SMS4B client for Laravel: SMS sending and phone verification by incoming call (… |
| 2026-12-27 13:53:44 | [dorothycpetersh194/wallet-diag](https://www.nuget.org/packages/dorothycpetersh194%2Fwallet-diag) | v1.0.0 | dorothycpetersh194 | Plain-language explanations and fix recipes for common wallet-state errors: non… |
| 2026-12-27 14:06:39 | [ptkrisnaanggara/nirabal](https://www.nuget.org/packages/ptkrisnaanggara%2Fnirabal) | v0.2.0 |  | Skor data pendaftaran yang tampak dummy atau spam |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
