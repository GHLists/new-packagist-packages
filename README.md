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

## Latest list — 2026-12-01 06:22 UTC

New packages created between 2026-12-01 05:20 UTC and 2026-12-01 06:22 UTC.

[Full CSV](data/new-packagist-packages-2026-12-01T06-22-56-455263Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-01 05:39:40 | [triomize/laravel-seo](https://www.nuget.org/packages/triomize%2Flaravel-seo) | v1.0.0 | Triomize | SEO, AEO and GEO content scoring for any Eloquent model: 47 local checks, schem… |
| 2026-12-01 05:40:12 | [pccomponentes/simple-state-machine](https://www.nuget.org/packages/pccomponentes%2Fsimple-state-machine) | v1.6.1 | Cristian Almohalla | Simple State Machine |
| 2026-12-01 05:51:24 | [wikigods/laravel-sidebar](https://www.nuget.org/packages/wikigods%2Flaravel-sidebar) | v1.0.0 | wikigods; Maatwebsite.nl | A sidebar builder for Laravel: menus, groups, items, badges, permissions and ca… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
