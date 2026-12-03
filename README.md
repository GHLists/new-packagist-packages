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

## Latest list — 2026-12-03 00:20 UTC

New packages created between 2026-12-02 23:20 UTC and 2026-12-03 00:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-03T00-20-40-346214Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-02 23:21:02 | [danilovl/page-audit-bundle](https://www.nuget.org/packages/danilovl%2Fpage-audit-bundle) | v0.0.1 |  | Symfony bundle that opens every page, form and API endpoint of the application… |
| 2026-12-02 23:37:41 | [edwtorba/fire](https://www.nuget.org/packages/edwtorba%2Ffire) | 3.1.2 |  | FIRE (Fast Initialization and Rebuilding of Environments): a standardized set o… |
| 2026-12-02 23:42:39 | [sandermuller/laravel-go-bridge](https://www.nuget.org/packages/sandermuller%2Flaravel-go-bridge) | v0.1.0 | Sander Muller | Dispatch jobs from Laravel PHP to a Laravel Go queue worker, and handle its cal… |
| 2026-12-02 23:45:42 | [datacircle/filament](https://www.nuget.org/packages/datacircle%2Ffilament) | v0.1.0 | Wayne Hamadi | Find the best GTM APIs. A Filament plugin for Laravel admin panels: a dashboard… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
