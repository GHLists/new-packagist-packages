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

## Latest list — 2026-12-01 22:20 UTC

New packages created between 2026-12-01 21:21 UTC and 2026-12-01 22:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-01T22-20-14-014308Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-01 21:24:40 | [jakub-lipinski/oxidize-for-laravel](https://www.nuget.org/packages/jakub-lipinski%2Foxidize-for-laravel) | v0.1.0 |  | Run a Laravel app and a Laravel for Rust app side by side, and move routes to R… |
| 2026-12-01 21:30:58 | [lapis/cms](https://www.nuget.org/packages/lapis%2Fcms) | v1.0.0 |  | File-routed, inline-editable CMS on top of Tempest PHP |
| 2026-12-01 21:35:57 | [fga-php/melange](https://www.nuget.org/packages/fga-php%2Fmelange) | v0.1.0 |  | PDO client for Melange, the PostgreSQL-native OpenFGA-compatible authorization… |
| 2026-12-01 21:42:32 | [pepperfm/sloyka-auth](https://www.nuget.org/packages/pepperfm%2Fsloyka-auth) | v0.2.15 |  | Optional session-based authentication and authorization |
| 2026-12-01 21:55:48 | [lapis/cookie-consent](https://www.nuget.org/packages/lapis%2Fcookie-consent) | v1.0.0 |  | Cookie consent for Lapis CMS: one accept-or-decline banner, scripts that wait f… |
| 2026-12-01 21:55:48 | [lapis/link-check](https://www.nuget.org/packages/lapis%2Flink-check) | v1.0.0 |  | Broken link report for Lapis CMS: checks the links editors put on pages, daily,… |
| 2026-12-01 21:55:48 | [lapis/map](https://www.nuget.org/packages/lapis%2Fmap) | v1.0.0 |  | Maps for Lapis CMS: a map block for OpenStreetMap, Google Maps and Mapbox, with… |
| 2026-12-01 21:55:48 | [lapis/opening-hours](https://www.nuget.org/packages/lapis%2Fopening-hours) | v1.0.0 |  | Opening hours for Lapis CMS: a block type, closed days, a toolbar panel and sch… |
| 2026-12-01 21:55:48 | [lapis/search](https://www.nuget.org/packages/lapis%2Fsearch) | v1.0.0 |  | Site search for Lapis CMS: a search page and an x-search component over the pub… |
| 2026-12-01 21:55:48 | [lapis/stats](https://www.nuget.org/packages/lapis%2Fstats) | v1.0.0 |  | Cookie-free visitor statistics for Lapis CMS: page views, visitors and referrer… |
| 2026-12-01 21:55:48 | [lapis/tailwind](https://www.nuget.org/packages/lapis%2Ftailwind) | v1.0.0 |  | Tailwind CSS for Lapis CMS: ./lapis tailwind:build with the standalone CLI, no… |
| 2026-12-01 22:04:01 | [entelisteam/lbaf-rabbit](https://www.nuget.org/packages/entelisteam%2Flbaf-rabbit) | 1.0.0 | Dim Entelis | RabbitMQ client and queue consumer daemon for LBAF. |
| 2026-12-01 22:07:40 | [nubos/starterkit](https://www.nuget.org/packages/nubos%2Fstarterkit) | v1.68.0 |  | A Laravel starter kit for multi-tenant business applications. Start with teams,… |
| 2026-12-01 22:14:30 | [lapis/app](https://www.nuget.org/packages/lapis%2Fapp) | v1.0.0 |  | A new site on Lapis CMS |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
