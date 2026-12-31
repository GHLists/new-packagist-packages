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

## Latest list — 2026-12-31 11:21 UTC

New packages created between 2026-12-31 10:22 UTC and 2026-12-31 11:21 UTC.

[Full CSV](data/new-packagist-packages-2026-12-31T11-21-06-249549Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-31 10:23:23 | [codehq-dk/my-dashboard-widget-generator](https://www.nuget.org/packages/codehq-dk%2Fmy-dashboard-widget-generator) | 1.0.3 | Jesper Østergaard Jensen | CodeHq-dk - Mydashboard module for generating a new widget |
| 2026-12-31 10:23:36 | [diepxuan/laravel-catalog](https://www.nuget.org/packages/diepxuan%2Flaravel-catalog) | 5.1.4 | Tran Ngoc Duc | Catalog package for DXPanel |
| 2026-12-31 10:24:47 | [kiltau/translation-status](https://www.nuget.org/packages/kiltau%2Ftranslation-status) | v1.0.0 | Dmitrij Kiltau | Backend module that shows which translations are missing, outdated or untransla… |
| 2026-12-31 10:34:43 | [kiltau/content-audit](https://www.nuget.org/packages/kiltau%2Fcontent-audit) | v1.0.0 | Dmitrij Kiltau | Backend module that lists pages due for a review and content without meta descr… |
| 2026-12-31 10:36:44 | [dskripchenko/laravel-admin-wiki](https://www.nuget.org/packages/dskripchenko%2Flaravel-admin-wiki) | v0.1.0 | Denis Skripchenko | A Confluence-like wiki for dskripchenko/laravel-admin: spaces, page trees, Mark… |
| 2026-12-31 10:47:06 | [loki/magento2-admin-product](https://www.nuget.org/packages/loki%2Fmagento2-admin-product) | 0.1.0 |  | Products grid and product form in the Magento Admin Panel built with Loki Admin… |
| 2026-12-31 10:57:55 | [loki/magento2-admin-search-synonyms](https://www.nuget.org/packages/loki%2Fmagento2-admin-search-synonyms) | 0.1.0 |  | Search Synonyms grid and form in the Magento Admin Panel built with Loki Admin… |
| 2026-12-31 11:04:01 | [maarheeze/pdf-laravel](https://www.nuget.org/packages/maarheeze%2Fpdf-laravel) | 1.0.0 |  | make pdfs from blade views in laravel, and show, download or save them |
| 2026-12-31 11:16:23 | [survos/blend](https://www.nuget.org/packages/survos%2Fblend) | 2.47.64 |  | Read Blender .blend files in PHP without Blender: the file's own struct catalog… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
