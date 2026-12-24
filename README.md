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

## Latest list — 2026-12-24 00:23 UTC

New packages created between 2026-12-23 23:21 UTC and 2026-12-24 00:23 UTC.

[Full CSV](data/new-packagist-packages-2026-12-24T00-23-32-284996Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-23 23:22:45 | [ruvelo/laravel-generators](https://www.nuget.org/packages/ruvelo%2Flaravel-generators) | v1.0.0 | François Bultez | make:migration:schema and make:migration:pivot for Laravel 12 and 13: a drop-in… |
| 2026-12-23 23:26:08 | [venshack/venshack-php](https://www.nuget.org/packages/venshack%2Fvenshack-php) | v0.1.1 | Venshack Technologies Limited | Official Venshack developer API library for PHP: electricity vending, access co… |
| 2026-12-23 23:32:57 | [tryhackx/flarum-advanced-pages](https://www.nuget.org/packages/tryhackx%2Fflarum-advanced-pages) | 2.5.0 | TryHackX | Create advanced custom pages with HTML, BBCode, Markdown, PHP, or plain text, f… |
| 2026-12-23 23:48:11 | [atldays/sitemap-parser](https://www.nuget.org/packages/atldays%2Fsitemap-parser) | v1.0.0 | Anjey Tsibylskij | PHP sitemap parser for XML sitemaps, nested sitemap indexes and gzip files. Rea… |
| 2026-12-24 00:02:55 | [rguezque/route-engine](https://www.nuget.org/packages/rguezque%2Froute-engine) | v1.0.1 | Luis Rodriguez | A simple router implementation for PHP |
| 2026-12-24 00:12:06 | [ruvelo/laravel-errors](https://www.nuget.org/packages/ruvelo%2Flaravel-errors) | v1.0.0-beta.1 | François Bultez | Error tracking inside your Laravel app: production errors grouped by where they… |
| 2026-12-24 00:21:21 | [sunnysideup/elemental-search](https://www.nuget.org/packages/sunnysideup%2Felemental-search) | 1.0.0 | Nivanka Fonseka | Full text search for elemental module |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
