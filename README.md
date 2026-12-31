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

## Latest list — 2026-12-31 15:22 UTC

New packages created between 2026-12-31 14:24 UTC and 2026-12-31 15:22 UTC.

[Full CSV](data/new-packagist-packages-2026-12-31T15-22-19-762651Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-31 14:41:00 | [john-hasher/jh-cms](https://www.nuget.org/packages/john-hasher%2Fjh-cms) | v1.0.0 | John-Hasher | Self-hosted PHP 8.5+ Community CMS with optional BitTorrent P2P file distributi… |
| 2026-12-31 14:43:46 | [adachsoft/project-metrics-php-complexity](https://www.nuget.org/packages/adachsoft%2Fproject-metrics-php-complexity) | v0.1.0 | Arkadiusz Adach | PHP method complexity metrics for adachsoft/project-metrics: cyclomatic complex… |
| 2026-12-31 14:58:50 | [adachsoft/project-metrics-typing](https://www.nuget.org/packages/adachsoft%2Fproject-metrics-typing) | v0.1.0 | Arkadiusz Adach | PHP typing quality metrics for adachsoft/project-metrics: missing types, mixed,… |
| 2026-12-31 15:15:40 | [beromir/kirby-mcp](https://www.nuget.org/packages/beromir%2Fkirby-mcp) | v0.1.0 |  | OAuth 2.1 Model Context Protocol (MCP) server plugin for Kirby 6 |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
