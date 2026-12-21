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

## Latest list — 2026-12-21 11:21 UTC

New packages created between 2026-12-21 10:22 UTC and 2026-12-21 11:21 UTC.

[Full CSV](data/new-packagist-packages-2026-12-21T11-21-13-436066Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-21 10:24:01 | [nubos/starterkit](https://www.nuget.org/packages/nubos%2Fstarterkit) | v1.102.0 |  | A Laravel starter kit for multi-tenant business applications. Start with teams,… |
| 2026-12-21 10:30:24 | [adachsoft/draftboard-json](https://www.nuget.org/packages/adachsoft%2Fdraftboard-json) | v0.1.0 | Arkadiusz Adach | JSON file storage for adachsoft/draftboard graphs: one file per graph. |
| 2026-12-21 10:36:09 | [wizardinosds/eu-driving-time](https://www.nuget.org/packages/wizardinosds%2Feu-driving-time) | v0.1.0 | WZD DEV SOLUTIONS SRL | EU 561/2006 truck driving-time simulator: ETA and ETD with breaks, daily and we… |
| 2026-12-21 11:03:41 | [taketool/skilledmigration](https://www.nuget.org/packages/taketool%2Fskilledmigration) | 0.8.0 | Martin Keller | Console commands that import legacy-site content and bootstrap new tenant sites… |
| 2026-12-21 11:10:08 | [boyfromhell/gametracker-api](https://www.nuget.org/packages/boyfromhell%2Fgametracker-api) | v1.0.0 |  | PHP client for the GameTracker.ro API: game servers with their map, players, ra… |
| 2026-12-21 11:19:15 | [xbot-apps/guidelines](https://www.nuget.org/packages/xbot-apps%2Fguidelines) | v0.1.0 |  | Shared AI coding guidelines for Laravel Boost, published across xbot-apps Larav… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
