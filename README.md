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

## Latest list — 2026-12-04 21:21 UTC

New packages created between 2026-12-04 20:19 UTC and 2026-12-04 21:21 UTC.

[Full CSV](data/new-packagist-packages-2026-12-04T21-21-48-510413Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-04 21:00:04 | [phramecms/core](https://www.nuget.org/packages/phramecms%2Fcore) | v0.1.0 |  | The tiny micro-kernel of PhrameCMS — PSR-11 DI container, topological module lo… |
| 2026-12-04 21:00:42 | [phramecms/php-sdk](https://www.nuget.org/packages/phramecms%2Fphp-sdk) | v0.1.0 |  | Framework-agnostic PHP 8.5 PSR-18/PSR-17 SDK for the PhrameCMS Content, Config,… |
| 2026-12-04 21:04:33 | [phramecms/database](https://www.nuget.org/packages/phramecms%2Fdatabase) | v0.1.0 |  | Portable database abstraction for PhrameCMS — connection interface, fluent quer… |
| 2026-12-04 21:04:53 | [phramecms/routing](https://www.nuget.org/packages/phramecms%2Frouting) | v0.1.0 |  | PSR-7 / PSR-15 HTTP routing, middleware dispatch, and structured error handling… |
| 2026-12-04 21:05:13 | [phramecms/cli](https://www.nuget.org/packages/phramecms%2Fcli) | v0.1.0 |  | Structured, JSON-capable command-line module for PhrameCMS — auto-discovered CL… |
| 2026-12-04 21:07:35 | [phramecms/config](https://www.nuget.org/packages/phramecms%2Fconfig) | v0.1.0 |  | Configuration Management (CMI) for PhrameCMS — pluggable storage, canonical JSO… |
| 2026-12-04 21:07:52 | [phramecms/user](https://www.nuget.org/packages/phramecms%2Fuser) | v0.1.0 |  | Identity, RBAC/ABAC authorization, first-class AI Agent credentials, and persis… |
| 2026-12-04 21:10:16 | [phramecms/proposal](https://www.nuget.org/packages/phramecms%2Fproposal) | v0.1.0 |  | AI-first Change Proposal Queue and Human Approval Workflow module for PhrameCMS. |
| 2026-12-04 21:11:47 | [phramecms/entity](https://www.nuget.org/packages/phramecms%2Fentity) | v0.1.0 |  | Dynamic Entity Types, Bundles, reusable Field Storage & Field Instances, plugga… |
| 2026-12-04 21:15:22 | [phramecms/admin](https://www.nuget.org/packages/phramecms%2Fadmin) | v0.1.0 |  | Server-rendered Twig Admin UI module for PhrameCMS. |
| 2026-12-04 21:15:32 | [phramecms/api](https://www.nuget.org/packages/phramecms%2Fapi) | v0.1.0 |  | Plug-and-play headless REST / JSON:API and dynamic OpenAPI 3.1 module for Phram… |
| 2026-12-04 21:15:43 | [phramecms/mcp](https://www.nuget.org/packages/phramecms%2Fmcp) | v0.1.0 |  | Native Model Context Protocol (MCP) JSON-RPC 2.0 server module for PhrameCMS. |
| 2026-12-04 21:18:20 | [phramecms/cms](https://www.nuget.org/packages/phramecms%2Fcms) | v0.1.0 |  | PhrameCMS metapackage bundling phramecms/core and all official PhrameCMS module… |
| 2026-12-04 21:20:03 | [augustash/wordpress-cron](https://www.nuget.org/packages/augustash%2Fwordpress-cron) | 1.0.0 | August Ash | Runs WP-Cron from an outside scheduler: a key-guarded URL that returns at once… |
| 2026-12-04 21:21:06 | [phramecms/skeleton](https://www.nuget.org/packages/phramecms%2Fskeleton) | v0.1.0 |  | Runnable PHP 8.5 starter project template for PhrameCMS. |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
