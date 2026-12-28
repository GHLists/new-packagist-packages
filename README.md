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

## Latest list — 2026-12-28 06:19 UTC

New packages created between 2026-12-28 05:19 UTC and 2026-12-28 06:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-28T06-19-49-029253Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-28 05:36:24 | [straventa/latih-snap](https://www.nuget.org/packages/straventa%2Flatih-snap) | v0.1.1 |  | Verify and sign SNAP BI payment callbacks and requests. Unofficial. |
| 2026-12-28 06:03:25 | [webrium/mcp](https://www.nuget.org/packages/webrium%2Fmcp) | 0.1.0 | benjamin-khalife | Model Context Protocol (MCP) server integration for the Webrium framework, buil… |
| 2026-12-28 06:04:47 | [viames/pair-starter](https://www.nuget.org/packages/viames%2Fpair-starter) | 5.0.0-alpha.2 |  | Start a Pair 5 PHP app with a working health endpoint and a tested customers AP… |
| 2026-12-28 06:10:08 | [viames/pair-api](https://www.nuget.org/packages/viames%2Fpair-api) | 5.0.0-alpha.2 | Viames Marino | Build blazing-fast PHP APIs with coding agents. Auth, ORM, OpenAPI and CLI incl… |
| 2026-12-28 06:13:13 | [tronergy/laravel-tron-payout-guard](https://www.nuget.org/packages/tronergy%2Flaravel-tron-payout-guard) | v1.0.0 | Tronergy | Laravel job middleware that forecasts the TRX fee of a USDT payout on TRON and… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
