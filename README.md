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

## Latest list — 2026-12-24 17:22 UTC

New packages created between 2026-12-24 16:20 UTC and 2026-12-24 17:22 UTC.

[Full CSV](data/new-packagist-packages-2026-12-24T17-22-07-582548Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-24 16:25:05 | [tiny-blocks/bsuid](https://www.nuget.org/packages/tiny-blocks%2Fbsuid) | 1.0.0 | Gustavo Freze de Araujo Santos | Models the WhatsApp business-scoped user ID (BSUID) as an immutable value objec… |
| 2026-12-24 16:27:36 | [forumwright/core](https://www.nuget.org/packages/forumwright%2Fcore) | v0.1.0-alpha.311 | Ernest Defoe | Forumwright core: self-hosted social + forum software on the open social web. |
| 2026-12-24 16:28:12 | [forumwright/forumwright](https://www.nuget.org/packages/forumwright%2Fforumwright) | v0.1.0-alpha.311 | Ernest Defoe | Forumwright: your community, on the open social web. |
| 2026-12-24 16:30:56 | [diepxuan/laravel-catalog](https://www.nuget.org/packages/diepxuan%2Flaravel-catalog) | 3.8.3 | Tran Ngoc Duc | Catalog package for DXPanel |
| 2026-12-24 16:33:06 | [narimangardi/laravel-disposable-guard](https://www.nuget.org/packages/narimangardi%2Flaravel-disposable-guard) | v1.0.0 | Nariman Gardi | Blocks disposable / temporary email addresses in Laravel using an always up-to-… |
| 2026-12-24 16:36:48 | [uams-web/aether-media-embeds](https://www.nuget.org/packages/uams-web%2Faether-media-embeds) | v0.1.0 | UAMS Web Services; Josh Daugh… | Video and audio URL rules, RSS feed reading, a lite video facade and podcast ep… |
| 2026-12-24 16:38:10 | [wcps/craft-responsive-chart-builder](https://www.nuget.org/packages/wcps%2Fcraft-responsive-chart-builder) | 1.0.0-beta.1 | Web Compositions | Responsive Chart Builder — native Craft 6 plugin. |
| 2026-12-24 16:44:44 | [uams-web/aether-infographic](https://www.nuget.org/packages/uams-web%2Faether-infographic) | v0.1.0 | UAMS Web Services; Josh Daugh… | An Infographic page builder block for Statamic: stat tiles and bar charts rende… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
