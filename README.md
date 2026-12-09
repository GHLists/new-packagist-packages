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

## Latest list — 2026-12-09 03:18 UTC

New packages created between 2026-12-09 02:19 UTC and 2026-12-09 03:18 UTC.

[Full CSV](data/new-packagist-packages-2026-12-09T03-18-56-681311Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-09 02:20:46 | [gemvc/response-html](https://www.nuget.org/packages/gemvc%2Fresponse-html) | 1.0.0 | Ali Khorsandfard | Opt-in HTML web page response, XSS-safe template engine, layouts, and data inje… |
| 2026-12-09 02:58:45 | [gemvc/response-mcp](https://www.nuget.org/packages/gemvc%2Fresponse-mcp) | 1.0.1 | Ali Khorsandfard | Model Context Protocol (MCP) JSON-RPC 2.0 & Streamable HTTP (SSE) response pack… |
| 2026-12-09 02:58:59 | [parallelogram/craft-r2](https://www.nuget.org/packages/parallelogram%2Fcraft-r2) | v0.1.0 | Parallelogram | Cloudflare R2 filesystem type for Craft CMS: keep originals and image variants… |
| 2026-12-09 03:02:32 | [fntechgit/base-api-utils-lv](https://www.nuget.org/packages/fntechgit%2Fbase-api-utils-lv) | v1.0.0-beta.1 |  | Shared API utilities (filters, ordering, pagination) for FN Laravel + Doctrine… |
| 2026-12-09 03:12:07 | [ggtopup/laravel-gg-pay](https://www.nuget.org/packages/ggtopup%2Flaravel-gg-pay) | v1.2.0 |  | Secure, developer-friendly Laravel SDK for GG Pay. |
| 2026-12-09 03:15:54 | [trendyminds/statamic-toolkit](https://www.nuget.org/packages/trendyminds%2Fstatamic-toolkit) | v1.0.0 |  | Admin changes lock and database export for TrendyMinds Statamic sites |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
