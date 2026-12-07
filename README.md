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

## Latest list — 2026-12-07 13:19 UTC

New packages created between 2026-12-07 12:20 UTC and 2026-12-07 13:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-07T13-19-22-86994Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-07 12:28:02 | [plancaliber/flarum-imperial-scale](https://www.nuget.org/packages/plancaliber%2Fflarum-imperial-scale) | v1.0.0 | Clara Sutton | US residential imperial floor plan sheet scale (1/4"=1'-0" / 1/8"=1'-0") and 20… |
| 2026-12-07 12:30:28 | [marketcanopy/sdk](https://www.nuget.org/packages/marketcanopy%2Fsdk) | v0.1.1 |  | PHP client for the Market Canopy API, generated with Kiota. |
| 2026-12-07 12:36:23 | [ssulima/filament-sso](https://www.nuget.org/packages/ssulima%2Ffilament-sso) | v0.1.0 | Sebastian Sulima | Universal multi-provider OIDC single sign-on plugin for Filament panels. |
| 2026-12-07 12:41:34 | [muensmedia/filament-news-feed](https://www.nuget.org/packages/muensmedia%2Ffilament-news-feed) | 0.9.0 | Josef Brennecke | This package adds a news feed to any Filament dashboard, allowing you to inform… |
| 2026-12-07 13:03:25 | [omeka-s-contrib/omeka-s-cli-extension](https://www.nuget.org/packages/omeka-s-contrib%2Fomeka-s-cli-extension) | v0.1.0 | Frederic Lamsens | Interfaces for omeka-s-cli extension commands: commands an Omeka S module adds… |
| 2026-12-07 13:18:21 | [ismailnakkar/laravel-throttled-requests](https://www.nuget.org/packages/ismailnakkar%2Flaravel-throttled-requests) | v0.1.0 | Ismail Nakkar | Friendly answers to Laravel's throttled requests: a form goes back with its inp… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
