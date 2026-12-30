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

## Latest list — 2026-12-30 20:21 UTC

New packages created between 2026-12-30 19:19 UTC and 2026-12-30 20:21 UTC.

[Full CSV](data/new-packagist-packages-2026-12-30T20-21-28-242853Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-30 19:25:26 | [diepxuan/laravel-catalog](https://www.nuget.org/packages/diepxuan%2Flaravel-catalog) | 4.8.2 | Tran Ngoc Duc | Catalog package for DXPanel |
| 2026-12-30 19:25:26 | [diepxuan/laravel-simba](https://www.nuget.org/packages/diepxuan%2Flaravel-simba) | 1.6.8 | Tran Ngoc Duc | Laravel Integration With Simba |
| 2026-12-30 19:34:46 | [birchseek/laravel](https://www.nuget.org/packages/birchseek%2Flaravel) | v1.0.0 | BirchSeek | Receives SEO articles from BirchSeek in a Laravel app: signature check, typed a… |
| 2026-12-30 19:40:38 | [elephpant/laravel-esignature](https://www.nuget.org/packages/elephpant%2Flaravel-esignature) | v0.1.0 | Wilder Amorim | A unified electronic signature API for Laravel. |
| 2026-12-30 19:49:41 | [anvildev/craft-multiplayer](https://www.nuget.org/packages/anvildev%2Fcraft-multiplayer) | 1.0.0-beta.1 | Anvil Dev | Real-time co-editing of entries, shared drafts, assets and user accounts in Cra… |
| 2026-12-30 19:54:38 | [jdoder260/scraper-check](https://www.nuget.org/packages/jdoder260%2Fscraper-check) | v0.1.2 |  | An "Are you human?" page for the visitors of your PHP site who look like scrape… |
| 2026-12-30 19:59:01 | [adachsoft/dashboard-layout-json](https://www.nuget.org/packages/adachsoft%2Fdashboard-layout-json) | v0.1.1 | Arkadiusz Adach | JSON file storage adapter for dashboard layouts. |
| 2026-12-30 20:00:38 | [cimple-tsio/filament-live-theme](https://www.nuget.org/packages/cimple-tsio%2Ffilament-live-theme) | v0.1.0 |  | Click any part of your Filament panel and restyle it live, straight from the br… |
| 2026-12-30 20:00:47 | [jdoder260/laravel-scraper-check](https://www.nuget.org/packages/jdoder260%2Flaravel-scraper-check) | v0.1.1 |  | An "Are you human?" page for the visitors of your Laravel site who look like sc… |
| 2026-12-30 20:01:02 | [jdoder260/symfony-scraper-check](https://www.nuget.org/packages/jdoder260%2Fsymfony-scraper-check) | v0.1.1 |  | An "Are you human?" page for the visitors of your Symfony site who look like sc… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
