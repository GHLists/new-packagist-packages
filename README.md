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

## Latest list — 2026-12-26 17:20 UTC

New packages created between 2026-12-26 16:20 UTC and 2026-12-26 17:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-26T17-20-47-691589Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-26 16:29:11 | [wkvs/wkvs-essentials](https://www.nuget.org/packages/wkvs%2Fwkvs-essentials) | v1.0.2 |  | A library with essential functions for WKVS |
| 2026-12-26 16:36:50 | [pocketalert/pocketalert-php](https://www.nuget.org/packages/pocketalert%2Fpocketalert-php) | v0.1.1 | Pocket Alert | Official PHP SDK for the Pocket Alert push-notification API |
| 2026-12-26 17:11:19 | [fronx/laravel-translation-migrations](https://www.nuget.org/packages/fronx%2Flaravel-translation-migrations) | v1.0.0 | Fronx Team | Versioned, reversible translation migrations for Laravel: ship texts to the dat… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
