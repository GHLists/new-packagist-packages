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

## Latest list — 2026-12-29 08:21 UTC

New packages created between 2026-12-29 07:21 UTC and 2026-12-29 08:21 UTC.

[Full CSV](data/new-packagist-packages-2026-12-29T08-21-25-489408Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-29 07:23:19 | [bfsgradar/typo3-kuendigungsbutton](https://www.nuget.org/packages/bfsgradar%2Ftypo3-kuendigungsbutton) | v1.0.0 | BFSG-Radar | Kündigungsbutton nach § 312k BGB für TYPO3: Footer-Link „Verträge hier kündigen… |
| 2026-12-29 07:27:06 | [bherila/hls-transcoder-laravel](https://www.nuget.org/packages/bherila%2Fhls-transcoder-laravel) | v0.3.0 |  | Read what s3-hls-transcoder is doing, wake it and retry failed videos from a La… |
| 2026-12-29 07:31:51 | [adachsoft/task-json-directory](https://www.nuget.org/packages/adachsoft%2Ftask-json-directory) | v0.1.1 | Arkadiusz Adach | Multi-file JSON directory implementation of the adachsoft/task-contracts task a… |
| 2026-12-29 07:37:47 | [genie/eav](https://www.nuget.org/packages/genie%2Feav) | v0.1.0 |  | Laravel Eloquent Entity-Attribute-Value models with localized Admin CRUD. |
| 2026-12-29 07:46:52 | [aksoyih/maybe](https://www.nuget.org/packages/aksoyih%2Fmaybe) | v0.1.0 | Haluk Aksoy | An if for conditions you cannot write in code, answered with a probability |
| 2026-12-29 07:48:10 | [osamamq/nds-blade](https://www.nuget.org/packages/osamamq%2Fnds-blade) | v0.1.0 |  | Unofficial Blade components for the Saudi National Design System (Platforms Cod… |
| 2026-12-29 07:53:56 | [kenny1911/doctrine-views-sync-bundle](https://www.nuget.org/packages/kenny1911%2Fdoctrine-views-sync-bundle) | 0.1.0 | Kenny1911 |  |
| 2026-12-29 07:56:47 | [freeframework/page-service-redirect](https://www.nuget.org/packages/freeframework%2Fpage-service-redirect) | v1.0.0 | Aleksey Anikeev | Page service for redirect from FreeFramework. Alpha version. |
| 2026-12-29 07:57:51 | [adachsoft/event-dispatcher](https://www.nuget.org/packages/adachsoft%2Fevent-dispatcher) | v0.1.0 | Arkadiusz Adach | Framework-independent synchronous PSR-14 event dispatcher and listener provider… |
| 2026-12-29 08:15:38 | [mathsgod/vx-www-dist](https://www.nuget.org/packages/mathsgod%2Fvx-www-dist) | 1.0.0 |  | Compiled VX frontend assets for PUXT-VX |
| 2026-12-29 08:17:14 | [buildwithnam/filament-b2b-quotes](https://www.nuget.org/packages/buildwithnam%2Ffilament-b2b-quotes) | v0.1.0 | Nam Hoang | Model-agnostic B2B quotes (RFQ) for Laravel and Filament: draft, send, accept o… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
