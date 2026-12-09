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

## Latest list — 2026-12-09 15:21 UTC

New packages created between 2026-12-09 14:23 UTC and 2026-12-09 15:21 UTC.

[Full CSV](data/new-packagist-packages-2026-12-09T15-21-11-664481Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-09 14:39:37 | [silvershop-suite/gift-wrap](https://www.nuget.org/packages/silvershop-suite%2Fgift-wrap) | 1.0.0 | Remy Vaartjes; SilverShop-Sui… | Gift options for SilverShop: an opt-in "this is a gift" block at checkout with… |
| 2026-12-09 15:05:23 | [coworkingview/flarum-coworkingview](https://www.nuget.org/packages/coworkingview%2Fflarum-coworkingview) | v0.1.0 | CoworkingView | Flarum BBCode that links city names to coworking space and office price pages o… |
| 2026-12-09 15:06:41 | [generoi/gds-telemetry](https://www.nuget.org/packages/generoi%2Fgds-telemetry) | v0.1.0 | Genero | Privacy-safe aggregate telemetry for WordPress sites (AI agent search, site sea… |
| 2026-12-09 15:10:34 | [n5s/wp-block-visitor](https://www.nuget.org/packages/n5s%2Fwp-block-visitor) | 0.1.0 | Nicolas Lemoine | Traverse and transform WordPress block trees with visitors, then serialize them… |
| 2026-12-09 15:11:08 | [qalainau/loupe-filament](https://www.nuget.org/packages/qalainau%2Floupe-filament) | v0.1.0 |  | Zero-config Loupe visual testing manifest & Pest/PHPUnit adapter for Filament P… |
| 2026-12-09 15:11:08 | [qalainau/loupe-laravel](https://www.nuget.org/packages/qalainau%2Floupe-laravel) | v0.1.0 |  | Zero-config Loupe visual testing manifest adapter for Laravel PHP (Inertia, Liv… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
