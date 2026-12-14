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

## Latest list — 2026-12-14 22:22 UTC

New packages created between 2026-12-14 21:23 UTC and 2026-12-14 22:22 UTC.

[Full CSV](data/new-packagist-packages-2026-12-14T22-22-43-940567Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-14 21:30:14 | [wyrihaximus/react-pace](https://www.nuget.org/packages/wyrihaximus%2Freact-pace) | 1.0.0 |  | ⏳ Pace long loops so they don't block the ReactPHP event loop |
| 2026-12-14 22:02:02 | [asciito/wordpress-vite](https://www.nuget.org/packages/asciito%2Fwordpress-vite) | v0.1.0 | Ayax Córdova | Vite for WordPress themes and plugins: HMR through a hot file in development, a… |
| 2026-12-14 22:10:37 | [skyraptor/laravel-sitemap-spatie-settings](https://www.nuget.org/packages/skyraptor%2Flaravel-sitemap-spatie-settings) | v0.1.0 | Patrick Henninger | Spatie Laravel Settings integration for Laravel Sitemap |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
