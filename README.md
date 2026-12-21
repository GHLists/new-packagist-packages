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

## Latest list — 2026-12-21 19:19 UTC

New packages created between 2026-12-21 18:20 UTC and 2026-12-21 19:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-21T19-19-13-728147Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-21 18:25:37 | [neocommerce-dev/sw-theme-neocommerce](https://www.nuget.org/packages/neocommerce-dev%2Fsw-theme-neocommerce) | 0.1.0 | NeoCommerce Dev | Minimalist editorial Shopware 6.7 storefront theme with Shopping Experiences bl… |
| 2026-12-21 18:26:33 | [sirix/mezzio-scheduler](https://www.nuget.org/packages/sirix%2Fmezzio-scheduler) | 0.1.0 | Sirix | Scheduler for Mezzio: runs laminas-cli console commands on a schedule declared… |
| 2026-12-21 18:27:36 | [jovian/topside-freetype](https://www.nuget.org/packages/jovian%2Ftopside-freetype) | 0.12.0 | Angel Gonzalez | FreeType font loading for Venusian Topside (A VenusianPHP Framework) |
| 2026-12-21 18:27:56 | [jovian/topside-fontconfig](https://www.nuget.org/packages/jovian%2Ftopside-fontconfig) | 0.12.0 | Angel Gonzalez | Fontconfig system font finder for Venusian Topside (A VenusianPHP Framework) |
| 2026-12-21 18:50:14 | [jovian/topside-glslang](https://www.nuget.org/packages/jovian%2Ftopside-glslang) | 0.12.0 | Angel Gonzalez | Glslang shader compiler for Venusian Topside (A VenusianPHP Framework) |
| 2026-12-21 18:55:38 | [ganda/page-builder](https://www.nuget.org/packages/ganda%2Fpage-builder) | v0.1.0 |  | Ganda Page Builder, a structured page editor for Filament |
| 2026-12-21 18:55:57 | [chkltlabs/laravel-plaid](https://www.nuget.org/packages/chkltlabs%2Flaravel-plaid) | v1.0.0 |  | Locally synchronized Plaid accounts, balances, and transactions for Laravel. |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
