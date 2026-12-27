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

## Latest list — 2026-12-27 20:21 UTC

New packages created between 2026-12-27 19:20 UTC and 2026-12-27 20:21 UTC.

[Full CSV](data/new-packagist-packages-2026-12-27T20-21-05-884075Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-27 19:30:32 | [birchseek/craft-birchseek](https://www.nuget.org/packages/birchseek%2Fcraft-birchseek) | 1.0.0 | BirchSeek | Receives articles from BirchSeek and saves them as entries, with images, SEO fi… |
| 2026-12-27 19:32:45 | [ssaezba/app-template-cli](https://www.nuget.org/packages/ssaezba%2Fapp-template-cli) | 0.1.0 | Sergio Sáez | Base template of a command line application built with ssaezba/app-support |
| 2026-12-27 19:32:45 | [ssaezba/app-template-model](https://www.nuget.org/packages/ssaezba%2Fapp-template-model) | 0.1.0 | Sergio Sáez | Template of a command line application with a data model, built with ssaezba/ap… |
| 2026-12-27 19:33:17 | [genie/units](https://www.nuget.org/packages/genie%2Funits) | v1.0.0 |  | PHP customizable unit converter |
| 2026-12-27 19:47:34 | [dariodelogu/monti-package-mcp](https://www.nuget.org/packages/dariodelogu%2Fmonti-package-mcp) | 1.0.0 |  | MCP server with OAuth login |
| 2026-12-27 19:47:35 | [dariodelogu/monti-package-mcp-monti-connector](https://www.nuget.org/packages/dariodelogu%2Fmonti-package-mcp-monti-connector) | 1.0.0 |  | A module that turns a monti project into an MCP server with OAuth login |
| 2026-12-27 19:51:49 | [abdulmoueed6alvi/devalue](https://www.nuget.org/packages/abdulmoueed6alvi%2Fdevalue) | v0.1.0 | Abdul Moueed Alvi | devalue for PHP: read and write the data format SvelteKit uses (dates, Map, Set… |
| 2026-12-27 20:04:39 | [gouveatech/framework](https://www.nuget.org/packages/gouveatech%2Fframework) | v0.1.0 | Angelo Gouvea | Curated, modular application bootstrap for the GouveaTech PHP Framework. |
| 2026-12-27 20:07:13 | [qiick/laravel-ai-conversations](https://www.nuget.org/packages/qiick%2Flaravel-ai-conversations) | v1.0.0-rc.1 | Qiick | Organisation-scoped conversation memory and privacy lifecycle for the Laravel A… |
| 2026-12-27 20:18:43 | [tryhackx/flarum-cover-studio](https://www.nuget.org/packages/tryhackx%2Fflarum-cover-studio) | v2.4.4 | TryHackX | Profile covers with a position and zoom that anyone can set, kept in the FoF Up… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
