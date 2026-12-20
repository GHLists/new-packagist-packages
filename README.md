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

## Latest list — 2026-12-20 23:22 UTC

New packages created between 2026-12-20 22:19 UTC and 2026-12-20 23:22 UTC.

[Full CSV](data/new-packagist-packages-2026-12-20T23-22-02-628329Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-20 22:35:39 | [wapplersystems/commerce](https://www.nuget.org/packages/wapplersystems%2Fcommerce) | 14.0.1 | Sven Wappler | E-commerce for TYPO3 v14: catalog with attribute sets (EAV) and all Magento pro… |
| 2026-12-20 22:43:46 | [grommasdietz/kirby-button-send](https://www.nuget.org/packages/grommasdietz%2Fkirby-button-send) | 1.0.0 | Grommas Dietz | A button that sends a page by mail |
| 2026-12-20 23:00:09 | [arsam/laravel](https://www.nuget.org/packages/arsam%2Flaravel) | v1.0.0 |  | Official modern Laravel SDK for the Arsam M2M Fintech & Identity Verification A… |
| 2026-12-20 23:02:35 | [tamga/excel](https://www.nuget.org/packages/tamga%2Fexcel) | v0.1.0 |  | Fast, streaming, dependency-free XLSX writer for PHP with a typed, schema-first… |
| 2026-12-20 23:08:20 | [marekskopal/typo3-gallery](https://www.nuget.org/packages/marekskopal%2Ftypo3-gallery) | v1.0.0 | Marek Skopal | Gallery - Photo albums with a dependency-free lightbox for TYPO3 CMS |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
