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

## Latest list — 2026-11-28 22:19 UTC

New packages created between 2026-11-28 21:20 UTC and 2026-11-28 22:19 UTC.

[Full CSV](data/new-packagist-packages-2026-11-28T22-19-53-120913Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-11-28 21:26:28 | [survos/names-bundle](https://www.nuget.org/packages/survos%2Fnames-bundle) | 2.46.4 |  | Deterministic lookups of common English given names and surnames, from a DuckDB… |
| 2026-11-28 21:50:21 | [mettr/mettr](https://www.nuget.org/packages/mettr%2Fmettr) | v0.1.0 |  | Send a PHP app's own events to mettr, live analytics for websites and SaaS prod… |
| 2026-11-28 21:53:14 | [chx2/steamidparser](https://www.nuget.org/packages/chx2%2Fsteamidparser) | v2.0.0 | Christopher O. Hackett | A PHP class to convert Steam Profile URLS to SteamID, Community, and UserID's |
| 2026-11-28 22:12:59 | [johwi-studio/artisan-ui](https://www.nuget.org/packages/johwi-studio%2Fartisan-ui) | v0.1.0 | johwi-studio | A lightweight web UI to browse and run Laravel Artisan commands without the CLI. |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
