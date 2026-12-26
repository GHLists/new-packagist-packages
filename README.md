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

## Latest list — 2026-12-26 10:19 UTC

New packages created between 2026-12-26 09:21 UTC and 2026-12-26 10:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-26T10-19-37-689673Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-26 09:28:08 | [instacks/filedb](https://www.nuget.org/packages/instacks%2Ffiledb) | 3.0.0 | Jannis Rondorf | Flat file DB based on JSON files |
| 2026-12-26 09:41:37 | [biolabrun/sdk](https://www.nuget.org/packages/biolabrun%2Fsdk) | v0.1.0 | BioLab.run | Official PHP SDK for the BioLab.run API: workspaces, projects, samples, runs, e… |
| 2026-12-26 09:46:38 | [instacks/useraccess](https://www.nuget.org/packages/instacks%2Fuseraccess) | 3.0.0 | Jannis Rondorf | UserAccess |
| 2026-12-26 09:58:38 | [cmspaca/rt-simpleosm](https://www.nuget.org/packages/cmspaca%2Frt-simpleosm) | v5.0.0 | Regis TEDONE | Insert a simple OpenStreetMap. No API key required! |
| 2026-12-26 09:58:38 | [syradev/rt_simpleosm](https://www.nuget.org/packages/syradev%2Frt_simpleosm) | v5.0.0 | Regis TEDONE | Insert a simple OpenStreetMap. No API key required! |
| 2026-12-26 10:13:38 | [chkltlabs/laravel-decoy](https://www.nuget.org/packages/chkltlabs%2Flaravel-decoy) | v0.1.0 |  | Application-level deception and AI security for Laravel |
| 2026-12-26 10:14:35 | [tryhackx/flarum-magnet-link](https://www.nuget.org/packages/tryhackx%2Fflarum-magnet-link) | 2.11.1 | TryHackX | Magnet links for Flarum: a card with the name, size, seeders and clicks, and th… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
