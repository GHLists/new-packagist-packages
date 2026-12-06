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

## Latest list — 2026-12-06 18:19 UTC

New packages created between 2026-12-06 17:20 UTC and 2026-12-06 18:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-06T18-19-31-877558Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-06 17:28:57 | [texyla/texyla](https://www.nuget.org/packages/texyla%2Ftexyla) | v1.0.0 |  | Universal Texy! editor and preview library. |
| 2026-12-06 17:31:32 | [ktulchu/yii2-temporal-analytics](https://www.nuget.org/packages/ktulchu%2Fyii2-temporal-analytics) | v1.1.0 |  | Declarative historical state analytics for Yii2 and PostgreSQL |
| 2026-12-06 17:32:50 | [eznix86/laravel-computer](https://www.nuget.org/packages/eznix86%2Flaravel-computer) | v0.1.0 | Bruno Bernard | Give AI agents a computer: one API for sandboxes, WebAssembly Linux, SSH server… |
| 2026-12-06 17:50:46 | [css-inline/css-inline](https://www.nuget.org/packages/css-inline%2Fcss-inline) | 0.26.0 |  | High-performance library for inlining CSS into HTML 'style' attributes |
| 2026-12-06 17:57:15 | [nubos/starterkit](https://www.nuget.org/packages/nubos%2Fstarterkit) | v1.79.0 |  | A Laravel starter kit for multi-tenant business applications. Start with teams,… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
