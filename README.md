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

## Latest list — 2026-12-09 18:21 UTC

New packages created between 2026-12-09 17:21 UTC and 2026-12-09 18:21 UTC.

[Full CSV](data/new-packagist-packages-2026-12-09T18-21-15-647245Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-09 17:32:26 | [piranha-software/laravel-toast](https://www.nuget.org/packages/piranha-software%2Flaravel-toast) | 1.0.0 | George Palmer | PiranhaToast - Tasty toast notifications for Laravel. |
| 2026-12-09 17:37:26 | [bignall/wp-site-sync](https://www.nuget.org/packages/bignall%2Fwp-site-sync) | v0.1.0 | Bignall | Share content between WordPress sites: per-site keys, a keyed REST feed, and co… |
| 2026-12-09 17:41:40 | [yu-laravel/webmcp](https://www.nuget.org/packages/yu-laravel%2Fwebmcp) | v1.0.1 | Yuriy Akishin | WebMCP tools for Laravel: describe a tool as a PHP class and AI agents in the b… |
| 2026-12-09 17:45:14 | [uriweb/uri-magazine](https://www.nuget.org/packages/uriweb%2Furi-magazine) | v1.0.1 | URI Web Communications | A tool that adds customizations for the magazine. |
| 2026-12-09 17:51:09 | [infrangible/m2-import-csv](https://www.nuget.org/packages/infrangible%2Fm2-import-csv) | 1.0.0 | Andreas Knollmann | Technical groundwork for imports of CSV files: reads CSV files with a header li… |
| 2026-12-09 18:11:51 | [infrangible/m2-import-catalog-product-csv](https://www.nuget.org/packages/infrangible%2Fm2-import-catalog-product-csv) | 1.0.0 | Andreas Knollmann | Imports products from CSV files: upload in the admin or files in a folder, with… |
| 2026-12-09 18:17:30 | [ismailnakkar/laravel-site-hosts](https://www.nuget.org/packages/ismailnakkar%2Flaravel-site-hosts) | v1.0.0 | Ismail Nakkar | The hosts one Laravel app serves, read from config in one canonical form: reque… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
