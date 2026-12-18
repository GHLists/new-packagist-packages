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

## Latest list — 2026-12-18 07:21 UTC

New packages created between 2026-12-18 06:21 UTC and 2026-12-18 07:21 UTC.

[Full CSV](data/new-packagist-packages-2026-12-18T07-21-26-646718Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-18 06:26:01 | [mage2expert/hyva-compat-product-labels](https://www.nuget.org/packages/mage2expert%2Fhyva-compat-product-labels) | 1.0.0 | Magento Expert | Hyvä Theme compatibility module for Mage2Expert Product Labels (mage2expert/mod… |
| 2026-12-18 06:44:51 | [ideagrovestudio/basecoat-starter](https://www.nuget.org/packages/ideagrovestudio%2Fbasecoat-starter) | v1.0.0 |  | Install a Laravel 13 starter kit built with Basecoat UI. |
| 2026-12-18 06:53:08 | [gr/db](https://www.nuget.org/packages/gr%2Fdb) | v1.0.0 |  |  |
| 2026-12-18 06:55:02 | [mage2expert/hyva-compat-blog](https://www.nuget.org/packages/mage2expert%2Fhyva-compat-blog) | 1.0.0 | Magento Expert | Hyvä Theme compatibility module for Mage2Expert Blog (mage2expert/module-blog). |
| 2026-12-18 06:56:57 | [sejongtf/laravel-converse](https://www.nuget.org/packages/sejongtf%2Flaravel-converse) | 0.1.0 | Minhyung Park | Extensions and drivers for Laravel Converse. |
| 2026-12-18 07:05:49 | [karelwintersky/arris.toolkit.callbacks](https://www.nuget.org/packages/karelwintersky%2Farris.toolkit.callbacks) | 0.99.0 | Karel Wintersky | Arris µFramework - unified callback compiler |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
