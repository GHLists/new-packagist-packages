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

## Latest list — 2026-12-22 18:20 UTC

New packages created between 2026-12-22 17:23 UTC and 2026-12-22 18:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-22T18-20-37-481351Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-22 17:25:17 | [jul6art/doctrine-mcp](https://www.nuget.org/packages/jul6art%2Fdoctrine-mcp) | v1.0.0 | Jul6Art | Read-only MCP server that explains the Doctrine model of a Symfony application… |
| 2026-12-22 17:26:30 | [skrynya/laravel-changelog](https://www.nuget.org/packages/skrynya%2Flaravel-changelog) | 2026.12.1 | Serhii Nekhaienko | Localized immutable release manifests, configurable version schemes, database s… |
| 2026-12-22 17:29:18 | [dept-of-scrapyard-robotics/ws281x](https://www.nuget.org/packages/dept-of-scrapyard-robotics%2Fws281x) | 0.12.0 | Angel Gonzalez | Drive WS2811, WS2812B and SK6812 addressable lights, as strings, rings and matr… |
| 2026-12-22 17:34:47 | [navinprakash/laravel-workflow-engine](https://www.nuget.org/packages/navinprakash%2Flaravel-workflow-engine) | v0.2.0 | Navin Riyaz | A versioned, graph-based workflow engine for Laravel applications. |
| 2026-12-22 17:35:23 | [xavizera/laravel-cloud-domains](https://www.nuget.org/packages/xavizera%2Flaravel-cloud-domains) | v0.1.0 | Henrique Xavier | Let your customers connect their own domains to your multi-tenant Laravel appli… |
| 2026-12-22 17:42:02 | [skrynya/laravel-measurements](https://www.nuget.org/packages/skrynya%2Flaravel-measurements) | 2026.12.1 | Serhii Nekhaienko | Immutable physical measurements, exact decimal unit conversions, JSON casts and… |
| 2026-12-22 17:54:40 | [bonker85/ai-context-packer](https://www.nuget.org/packages/bonker85%2Fai-context-packer) | v1.0.0 | Bonker85 | Zero-config AI Context Packer (Code + MySQL schema/data) into a single LLM-read… |
| 2026-12-22 17:55:48 | [skrynya/laravel-gtin](https://www.nuget.org/packages/skrynya%2Flaravel-gtin) | 2026.12.1 | Serhii Nekhaienko | GTIN-8, GTIN-12, GTIN-13 and GTIN-14 checksums, normalization and Laravel integ… |
| 2026-12-22 18:07:20 | [skrynya/laravel-userstamps](https://www.nuget.org/packages/skrynya%2Flaravel-userstamps) | 2026.12.1 | Serhii Nekhaienko | Configurable Eloquent creator and editor stamps with safe nullable foreign keys. |
| 2026-12-22 18:13:18 | [ruvelo/laravel-model](https://www.nuget.org/packages/ruvelo%2Flaravel-model) | v1.0.0 | François Bultez | Eloquent-style models without a database, for Laravel 12 and 13: a drop-in succ… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
