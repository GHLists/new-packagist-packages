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

## Latest list — 2026-11-30 15:19 UTC

New packages created between 2026-11-30 14:20 UTC and 2026-11-30 15:19 UTC.

[Full CSV](data/new-packagist-packages-2026-11-30T15-19-15-89191Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-11-30 14:29:06 | [studiometa/foehn-places](https://www.nuget.org/packages/studiometa%2Ffoehn-places) | 0.11.5 | Studio Meta | Place locator for Foehn — a place post type with native fields, an address geoc… |
| 2026-11-30 14:29:15 | [studiometa/foehn-search](https://www.nuget.org/packages/studiometa%2Ffoehn-search) | 0.11.5 | Studio Meta | Native search for Foehn — typo tolerance and relevance with Loupe, in SQLite, w… |
| 2026-11-30 14:48:49 | [nubos/starterkit](https://www.nuget.org/packages/nubos%2Fstarterkit) | v1.61.0 |  | A Laravel starter kit for multi-tenant business applications. Start with teams,… |
| 2026-11-30 14:54:18 | [georgringer/recordlist-filter](https://www.nuget.org/packages/georgringer%2Frecordlist-filter) | 0.1.0 | Georg Ringer | Record list filter - Nested AND/OR filter for the record list |
| 2026-11-30 14:58:12 | [datomatic/laravel-mcp-support](https://www.nuget.org/packages/datomatic%2Flaravel-mcp-support) | v1.0.0 |  | Shared building blocks for Datomatic's Laravel MCP servers: gated routes, audit… |
| 2026-11-30 15:01:37 | [maize-tech/laravel-azure-blob-storage](https://www.nuget.org/packages/maize-tech%2Flaravel-azure-blob-storage) | 1.0.0 | Enrico De Lazzari | Laravel filesystem driver for Azure Blob Storage, built on the Blob Storage RES… |
| 2026-11-30 15:15:29 | [pharaonic/laravel-architecture](https://www.nuget.org/packages/pharaonic%2Flaravel-architecture) | 13.0.0 | Moamen Eltouny (Raggi) | A lightweight architecture for Laravel applications: Actions, Tasks, Services,… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
