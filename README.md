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

## Latest list — 2026-12-28 07:22 UTC

New packages created between 2026-12-28 06:19 UTC and 2026-12-28 07:22 UTC.

[Full CSV](data/new-packagist-packages-2026-12-28T07-22-27-424801Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-28 06:21:07 | [rootsmm/smm-panel-script](https://www.nuget.org/packages/rootsmm%2Fsmm-panel-script) | v0.1.0 |  | Free SMM panel script in PHP and SQLite, MIT license. Prepaid balance, one API… |
| 2026-12-28 06:31:22 | [ampedradio/playlist-history](https://www.nuget.org/packages/ampedradio%2Fplaylist-history) | v0.1.0 | Bill Condo | Records what a radio station or stream plays, and keeps a playlist history with… |
| 2026-12-28 06:42:36 | [ialert/laravel](https://www.nuget.org/packages/ialert%2Flaravel) | v1.0.0 | iAlert | Official Laravel SDK for iAlert push notifications: a notification channel, a f… |
| 2026-12-28 06:48:41 | [oke15/laravel-vue-daisyui-starter-kit](https://www.nuget.org/packages/oke15%2Flaravel-vue-daisyui-starter-kit) | v0.1.1 |  | The skeleton application for the Laravel framework. |
| 2026-12-28 06:58:59 | [mindthedragons/mindthedragons](https://www.nuget.org/packages/mindthedragons%2Fmindthedragons) | v0.1.0 |  | The Mind the Dragons Hatchling for PHP: shows the owner of an MCP server how AI… |
| 2026-12-28 07:00:40 | [tincomply/tincomply](https://www.nuget.org/packages/tincomply%2Ftincomply) | v0.1.2 | TIN Comply | IRS TIN matching and TIN verification, EIN lookup, OFAC sanctions screening and… |
| 2026-12-28 07:07:40 | [adachsoft/ai-team-sdk](https://www.nuget.org/packages/adachsoft%2Fai-team-sdk) | v0.1.0 | Arkadiusz Adach | Typed PHP SDK (PSR-18) for the AI Agent API, generated from its OpenAPI specifi… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
