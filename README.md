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

## Latest list — 2026-12-07 09:20 UTC

New packages created between 2026-12-07 08:19 UTC and 2026-12-07 09:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-07T09-20-22-481875Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-07 08:21:56 | [mosaickit/laravel](https://www.nuget.org/packages/mosaickit%2Flaravel) | v1.0.0 |  | Declarative REST API, OpenAPI contract and admin panel for Laravel, generated f… |
| 2026-12-07 08:39:52 | [hitsteps/contao-analytics](https://www.nuget.org/packages/hitsteps%2Fcontao-analytics) | 1.0.0 | Hitsteps | Real-time visitor analytics and heatmaps for your Contao website. |
| 2026-12-07 08:50:46 | [sandritsch91/yii2-widget-yahe](https://www.nuget.org/packages/sandritsch91%2Fyii2-widget-yahe) | 1.0.0 | Sandritsch91 | Yii2 input widget for yahe (Yet Another HTML Editor): a dependency-free WYSIWYG… |
| 2026-12-07 08:51:27 | [plancaliber/silverstripe-imperial-scale](https://www.nuget.org/packages/plancaliber%2Fsilverstripe-imperial-scale) | v1.0.0 | Clara Sutton | US residential imperial floor plan sheet scale (1/4"=1'-0" / 1/8"=1'-0"), 2021… |
| 2026-12-07 08:51:30 | [plancaliber/contao-imperial-scale-bundle](https://www.nuget.org/packages/plancaliber%2Fcontao-imperial-scale-bundle) | v1.0.0 | Clara Sutton | US residential imperial floor plan sheet fit (1/4"=1'-0" / 1/8"=1'-0") and 2021… |
| 2026-12-07 08:55:43 | [novafonts/icons](https://www.nuget.org/packages/novafonts%2Ficons) | 1.0.0 |  | 1,400+ crisp 24x24 MIT SVG icons & Web Font kit for PHP & Laravel Blade |
| 2026-12-07 09:01:36 | [nesravomigarbi/teste-de-cidadania-portugal](https://www.nuget.org/packages/nesravomigarbi%2Fteste-de-cidadania-portugal) | v1.0.0 | Nesra Vomigarbi | Portuguese nationality statistics (INE acquisitions 2008-2025, Eurostat 1998-20… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
