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

## Latest list — 2026-12-03 14:21 UTC

New packages created between 2026-12-03 13:22 UTC and 2026-12-03 14:21 UTC.

[Full CSV](data/new-packagist-packages-2026-12-03T14-21-15-162842Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-03 13:26:45 | [falconmedia/magento2-agentic-checkout](https://www.nuget.org/packages/falconmedia%2Fmagento2-agentic-checkout) | 0.1.0 | Henk Valk | OpenAI Agentic Commerce Protocol (ACP) agentic checkout merchant API for Magent… |
| 2026-12-03 13:26:46 | [falconmedia/magento2-agentic-checkout-mollie](https://www.nuget.org/packages/falconmedia%2Fmagento2-agentic-checkout-mollie) | 0.1.0 | Henk Valk | Mollie hosted checkout pay URL provider for the FalconMedia ACP agentic checkout |
| 2026-12-03 13:36:15 | [johnnyxlemonade/framework](https://www.nuget.org/packages/johnnyxlemonade%2Fframework) | 1.0.0 |  | Modular PHP 8.3+ framework with PSR-based HTTP runtime, PSR-11 compatible DI co… |
| 2026-12-03 13:38:31 | [johnnyxlemonade/cms-core](https://www.nuget.org/packages/johnnyxlemonade%2Fcms-core) | 1.0.0 |  | Reusable public CMS route runtime for Lemonade. |
| 2026-12-03 13:40:17 | [johnnyxlemonade/admin-image](https://www.nuget.org/packages/johnnyxlemonade%2Fadmin-image) | 1.0.0 |  | Reusable Lemonade module image URL delivery over the Framework image pipeline. |
| 2026-12-03 13:42:10 | [johnnyxlemonade/email-generator](https://www.nuget.org/packages/johnnyxlemonade%2Femail-generator) | 1.0.0 |  | A component-based HTML email generator for Lemonade Framework. |
| 2026-12-03 13:44:03 | [johnnyxlemonade/profiler](https://www.nuget.org/packages/johnnyxlemonade%2Fprofiler) | 1.0.0 |  | Request, SQL and rendering profiler for Lemonade Framework with an interactive… |
| 2026-12-03 13:46:16 | [johnnyxlemonade/admin-platform](https://www.nuget.org/packages/johnnyxlemonade%2Fadmin-platform) | 1.0.0 |  | Reusable Lemonade administration and module platform. |
| 2026-12-03 13:49:22 | [johnnyxlemonade/admin-cms-content-types](https://www.nuget.org/packages/johnnyxlemonade%2Fadmin-cms-content-types) | 1.0.0 |  | Content type definitions for Lemonade CMS administration. |
| 2026-12-03 13:51:12 | [johnnyxlemonade/admin-cms-news](https://www.nuget.org/packages/johnnyxlemonade%2Fadmin-cms-news) | 1.0.0 |  | Reusable localized CMS news module for Lemonade Admin. |
| 2026-12-03 13:52:52 | [johnnyxlemonade/admin-cms-page](https://www.nuget.org/packages/johnnyxlemonade%2Fadmin-cms-page) | 1.0.0 |  | Hierarchical localized CMS pages for Lemonade Admin. |
| 2026-12-03 14:01:01 | [nubos/starterkit](https://www.nuget.org/packages/nubos%2Fstarterkit) | v1.71.0 |  | A Laravel starter kit for multi-tenant business applications. Start with teams,… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
