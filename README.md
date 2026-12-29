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

## Latest list — 2026-12-29 14:21 UTC

New packages created between 2026-12-29 13:23 UTC and 2026-12-29 14:21 UTC.

[Full CSV](data/new-packagist-packages-2026-12-29T14-21-26-454316Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-29 13:31:42 | [rugbyapi/php-sdk](https://www.nuget.org/packages/rugbyapi%2Fphp-sdk) | v1.0.0 | Rugby API | Official PHP client for the Rugby API: rugby union results since 1871, sevens a… |
| 2026-12-29 13:42:10 | [concrete5cojp/secret_preview_url](https://www.nuget.org/packages/concrete5cojp%2Fsecret_preview_url) | 0.9.1 |  | Get the link for sharing unpublished pages. |
| 2026-12-29 13:48:42 | [brunoscode/laravel-blocks](https://www.nuget.org/packages/brunoscode%2Flaravel-blocks) | v0.1.0 | Bruno Magnani | Typed, validated content blocks for Laravel: one laravel-data class per block t… |
| 2026-12-29 13:59:55 | [crawlora/fanaticslive](https://www.nuget.org/packages/crawlora%2Ffanaticslive) | v0.1.0 |  | PHP client for Crawlora's hosted Fanatics Live API. Access league and shop disc… |
| 2026-12-29 13:59:56 | [crawlora/collectr](https://www.nuget.org/packages/crawlora%2Fcollectr) | v0.1.0 |  | PHP client for Crawlora's hosted Collectr API. Access trading card and sealed p… |
| 2026-12-29 13:59:57 | [crawlora/kream](https://www.nuget.org/packages/crawlora%2Fkream) | v0.1.0 |  | PHP client for Crawlora's hosted KREAM API. Access product search, brands and c… |
| 2026-12-29 14:00:09 | [crawlora/arenaclub](https://www.nuget.org/packages/crawlora%2Farenaclub) | v0.1.0 |  | PHP client for Crawlora's hosted Arena Club API. Access marketplace listings an… |
| 2026-12-29 14:00:12 | [crawlora/tcdb](https://www.nuget.org/packages/crawlora%2Ftcdb) | v0.1.0 |  | PHP client for Crawlora's hosted TCDB API. Access trading card search, sets and… |
| 2026-12-29 14:00:13 | [crawlora/bunjang](https://www.nuget.org/packages/crawlora%2Fbunjang) | v0.1.0 |  | PHP client for Crawlora's hosted Bunjang API. Access marketplace listings, cate… |
| 2026-12-29 14:00:14 | [crawlora/yahooflea](https://www.nuget.org/packages/crawlora%2Fyahooflea) | v0.1.0 |  | PHP client for Crawlora's hosted Yahoo! Flea Market API. Access marketplace lis… |
| 2026-12-29 14:10:51 | [mbnaj/php-datatable](https://www.nuget.org/packages/mbnaj%2Fphp-datatable) | v1.0.0 | mbnaj | A database table as a page: list, search, filters, forms, inline edit, linked t… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
