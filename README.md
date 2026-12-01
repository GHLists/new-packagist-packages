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

## Latest list — 2026-12-01 14:20 UTC

New packages created between 2026-12-01 13:21 UTC and 2026-12-01 14:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-01T14-20-14-653533Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-01 13:37:13 | [fusion-stack/starter](https://www.nuget.org/packages/fusion-stack%2Fstarter) | v0.1.1 |  | An API-first Laravel starter kit with Fusion Stack: JSON:API, API keys and Sanc… |
| 2026-12-01 13:42:33 | [muhsubeqi/filament-studio-theme](https://www.nuget.org/packages/muhsubeqi%2Ffilament-studio-theme) | v1.0.1 |  | Modern Editorial Studio theme plugin for Filament v5 — customizable dark full-h… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
