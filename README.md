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

## Latest list — 2026-12-29 02:19 UTC

New packages created between 2026-12-29 01:19 UTC and 2026-12-29 02:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-29T02-19-51-815261Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-29 01:39:36 | [forumwright/seasons](https://www.nuget.org/packages/forumwright%2Fseasons) | 0.1.0 | Forumwright | Snow drifts on your cards, a scene behind the title, leaves, flowers and lanter… |
| 2026-12-29 01:40:40 | [gustavoulyssea/laravel-core](https://www.nuget.org/packages/gustavoulyssea%2Flaravel-core) | v0.0.2 |  | Reusable authentication and customer components for Laravel 10 |
| 2026-12-29 02:18:08 | [nettoweb/laravel-cms](https://www.nuget.org/packages/nettoweb%2Flaravel-cms) | v2.9.1 | Alexander Sidorenkov | 🌟 nettoweb: content management system for Laravel-based project |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
