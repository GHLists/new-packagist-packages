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

## Latest list — 2026-12-24 05:22 UTC

New packages created between 2026-12-24 04:20 UTC and 2026-12-24 05:22 UTC.

[Full CSV](data/new-packagist-packages-2026-12-24T05-22-57-353764Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-24 04:34:45 | [fileable/fileable-php](https://www.nuget.org/packages/fileable%2Ffileable-php) | v0.1.0 | Vexsyn Pty Ltd | PHP SDK for the Fileable API: compress, convert, merge and finish files from yo… |
| 2026-12-24 04:36:44 | [sunrice/saas](https://www.nuget.org/packages/sunrice%2Fsaas) | v0.1.1 |  | Workspaces, plans, invoices and payments for SaaS products built on Sunrice. Si… |
| 2026-12-24 04:49:01 | [diepxuan/laravel-catalog](https://www.nuget.org/packages/diepxuan%2Flaravel-catalog) | 3.5.2 | Tran Ngoc Duc | Catalog package for DXPanel |
| 2026-12-24 04:49:26 | [agent-penguin/laravel](https://www.nuget.org/packages/agent-penguin%2Flaravel) | v1.0.0 | Edna Labs LLC | Agent Penguin Laravel SDK for privacy-conscious server-side request analytics |
| 2026-12-24 05:04:56 | [uams-web/aether-map-embeds](https://www.nuget.org/packages/uams-web%2Faether-map-embeds) | v0.1.0 | UAMS Web Services; Josh Daugh… | Map embeds for UAMS Statamic sites: the map viewer partial, the static map URL… |
| 2026-12-24 05:05:15 | [uams-web/aether-seo](https://www.nuget.org/packages/uams-web%2Faether-seo) | v0.1.0 | UAMS Web Services; Josh Daugh… | SEO fields, head tags, document titles, robots.txt, sitemaps and a metadata aud… |
| 2026-12-24 05:13:05 | [uams-web/aether-filtered-list](https://www.nuget.org/packages/uams-web%2Faether-filtered-list) | v0.1.0 | UAMS Web Services; Josh Daugh… | A page builder block that shows a table as a searchable, filterable list of car… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
