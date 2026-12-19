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

## Latest list — 2026-12-19 16:19 UTC

New packages created between 2026-12-19 15:19 UTC and 2026-12-19 16:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-19T16-19-59-742674Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-19 15:24:24 | [se7enxweb/test-core](https://www.nuget.org/packages/se7enxweb%2Ftest-core) | v5.0.11.1 |  |  |
| 2026-12-19 15:26:58 | [shoplygg/shoply-php](https://www.nuget.org/packages/shoplygg%2Fshoply-php) | v0.13.13 |  | Shoply's API from your own server: every route as a method, safe retries, pages… |
| 2026-12-19 15:27:48 | [duolabs/leggerio](https://www.nuget.org/packages/duolabs%2Fleggerio) | 0.1.1 | Duo Labs | Leggerio page-speed service for Magento 2: the connector and the Page Speed rep… |
| 2026-12-19 15:27:48 | [duolabs/module-base](https://www.nuget.org/packages/duolabs%2Fmodule-base) | 0.1.3 | Duo Labs | Duo Labs base module: the Duo Labs admin menu with links to our sites, the list… |
| 2026-12-19 15:27:48 | [duolabs/module-leggerio-connector](https://www.nuget.org/packages/duolabs%2Fmodule-leggerio-connector) | 0.8.9 | Duo Labs | Leggerio page-speed service connector: serves optimized pages stored in the sho… |
| 2026-12-19 15:27:48 | [duolabs/module-leggerio-reports](https://www.nuget.org/packages/duolabs%2Fmodule-leggerio-reports) | 0.7.9 | Duo Labs | Leggerio page-speed report in the Magento admin (Duo Labs > Page Speed): before… |
| 2026-12-19 15:34:21 | [pouya1364/de-plz](https://www.nuget.org/packages/pouya1364%2Fde-plz) | v0.1.0 | pouya1364 | German postal codes (PLZ) for PHP: validation, federal state (Bundesland) looku… |
| 2026-12-19 15:38:52 | [emakurer/module-shipping](https://www.nuget.org/packages/emakurer%2Fmodule-shipping) | v1.0.0 | EMA Kurer ApS | EMA Kurer evening delivery carrier for Magento 2.4 and Adobe Commerce |
| 2026-12-19 15:44:49 | [pouya1364/de-plz-laravel](https://www.nuget.org/packages/pouya1364%2Fde-plz-laravel) | v0.1.0 | pouya1364 | Laravel validation rule for German postal codes (PLZ), with an optional federal… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
