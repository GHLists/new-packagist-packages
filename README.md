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

## Latest list — 2026-12-29 16:19 UTC

New packages created between 2026-12-29 15:21 UTC and 2026-12-29 16:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-29T16-19-01-789066Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-29 15:30:55 | [flatroy/laravel-apify](https://www.nuget.org/packages/flatroy%2Flaravel-apify) | v0.1.0 | George Daneke | A Laravel package that provides a convenient interface for integrating with the… |
| 2026-12-29 15:45:33 | [crawlora/cotopaxi](https://www.nuget.org/packages/crawlora%2Fcotopaxi) | v0.1.0 |  | PHP client for Crawlora's hosted Cotopaxi API. Access product listings and deta… |
| 2026-12-29 15:50:25 | [gouveatech/mcp-server](https://www.nuget.org/packages/gouveatech%2Fmcp-server) | v0.1.0 | Angelo Gouvêa Alves da Silva | Servidor MCP (Model Context Protocol) reutilizável em PHP puro, com contratos e… |
| 2026-12-29 16:10:09 | [gouveatech/devtools-mcp](https://www.nuget.org/packages/gouveatech%2Fdevtools-mcp) | v0.1.0 | Angelo Gouvêa Alves da Silva | Servidor MCP (Model Context Protocol) somente leitura em PHP para inspeção de p… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
