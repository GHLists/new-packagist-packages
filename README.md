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

## Latest list — 2026-11-30 11:19 UTC

New packages created between 2026-11-30 10:20 UTC and 2026-11-30 11:19 UTC.

[Full CSV](data/new-packagist-packages-2026-11-30T11-19-48-361523Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-11-30 10:26:40 | [gupalo/beeperbz-client](https://www.nuget.org/packages/gupalo%2Fbeeperbz-client) | 0.1 |  | PHP client for sending plain and rich messages to a beeperbz server |
| 2026-11-30 10:31:30 | [koderia-creative-lab/laravel-xpresspay](https://www.nuget.org/packages/koderia-creative-lab%2Flaravel-xpresspay) | v1.0.0 | Koderia Creative Lab | A modern Laravel client and driver for the XpressPay payment gateway. |
| 2026-11-30 10:47:13 | [code-pulse/laravel](https://www.nuget.org/packages/code-pulse%2Flaravel) | v1.0.0 | Code Pulse | Send this Laravel application's source to Code Pulse for analysis. No Git crede… |
| 2026-11-30 10:49:02 | [nubos/starterkit](https://www.nuget.org/packages/nubos%2Fstarterkit) | v1.60.0 |  | A Laravel starter kit for multi-tenant business applications. Start with teams,… |
| 2026-11-30 10:52:02 | [oxmark/oxmark](https://www.nuget.org/packages/oxmark%2Foxmark) | v0.1.0 |  | Markdown rendering with Mermaid diagrams and Shiki syntax highlighting, powered… |
| 2026-11-30 10:53:29 | [koderia-creative-lab/laravel-squad](https://www.nuget.org/packages/koderia-creative-lab%2Flaravel-squad) | v1.0.0 | Koderia Creative Lab | A modern Laravel client and driver for the Squad (HabariPay) payment gateway. |
| 2026-11-30 11:02:46 | [offsetwp/project-skeleton](https://www.nuget.org/packages/offsetwp%2Fproject-skeleton) | 1.0.0 | Jérôme Wohlschlegel | A WordPress project on the OffsetWP framework: core and extensions installed by… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
