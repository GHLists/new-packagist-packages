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

## Latest list — 2026-11-29 15:19 UTC

New packages created between 2026-11-29 14:20 UTC and 2026-11-29 15:19 UTC.

[Full CSV](data/new-packagist-packages-2026-11-29T15-19-22-954304Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-11-29 14:31:54 | [uams-web/aether-pages](https://www.nuget.org/packages/uams-web%2Faether-pages) | v0.1.0 | UAMS Web Services; Josh Daugh… | The pages collection for UAMS Statamic sites: its blueprint, fieldsets and beha… |
| 2026-11-29 14:40:17 | [klobanov/webman-cycle-orm](https://www.nuget.org/packages/klobanov%2Fwebman-cycle-orm) | v1.0.0 | Lobanov Kirill | Cycle ORM integration for webman: coroutine-safe Database/ORM, versioned migrat… |
| 2026-11-29 14:48:00 | [yii2-extensions/csv-export](https://www.nuget.org/packages/yii2-extensions%2Fcsv-export) | 0.1.0 | Wilmer Arambula | Yii2 extension data export to CSV file |
| 2026-11-29 15:09:19 | [fronx/laravel-permission-migrations](https://www.nuget.org/packages/fronx%2Flaravel-permission-migrations) | v0.1.0 | Fronx Team | Versioned, reversible permission migrations for spatie/laravel-permission, run… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
