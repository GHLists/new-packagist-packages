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

## Latest list — 2026-12-06 04:19 UTC

New packages created between 2026-12-06 03:21 UTC and 2026-12-06 04:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-06T04-19-44-877085Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-06 03:44:53 | [wyverent/wyverent](https://www.nuget.org/packages/wyverent%2Fwyverent) | v1.99.99 |  |  |
| 2026-12-06 03:46:53 | [pharaonic/laravel-tags](https://www.nuget.org/packages/pharaonic%2Flaravel-tags) | 13.0.0 | Moamen Eltouny (Raggi) | Polymorphic tags for Laravel Eloquent models: types, normalized names, aliases,… |
| 2026-12-06 04:00:18 | [loyaltte/loyaltte-php](https://www.nuget.org/packages/loyaltte%2Floyaltte-php) | v0.1.0 |  | Loyaltte server SDK for PHP: record bills and returns, look up customers, send… |
| 2026-12-06 04:09:45 | [sanvalabs/eloquent-slug](https://www.nuget.org/packages/sanvalabs%2Feloquent-slug) | v1.0.0 | Sanvalabs | Generate unique slugs for Eloquent models automatically. |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
