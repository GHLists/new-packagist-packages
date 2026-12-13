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

## Latest list — 2026-12-13 11:20 UTC

New packages created between 2026-12-13 10:20 UTC and 2026-12-13 11:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-13T11-20-08-875557Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-13 10:23:46 | [leaflow/flarum-cloud](https://www.nuget.org/packages/leaflow%2Fflarum-cloud) | v1.0.0 |  | Independent Leaflow recommendations and content moderation for Flarum. |
| 2026-12-13 11:00:03 | [licentra/laravel](https://www.nuget.org/packages/licentra%2Flaravel) | v1.0.0 |  | Issue, revoke and manage Licentra licenses from a Laravel storefront. |
| 2026-12-13 11:04:15 | [filagora/filagora-mcp](https://www.nuget.org/packages/filagora%2Ffilagora-mcp) | v0.1.0 |  | A read-only MCP server for Filagora forums: AI assistants search and read publi… |
| 2026-12-13 11:09:05 | [adachsoft/codegen-contract-http](https://www.nuget.org/packages/adachsoft%2Fcodegen-contract-http) | v0.1.0 | Arkadiusz Adach | Generate PSR-18 HTTP clients and servers from PHP service contracts. |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
