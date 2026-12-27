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

## Latest list — 2026-12-27 15:20 UTC

New packages created between 2026-12-27 14:21 UTC and 2026-12-27 15:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-27T15-20-36-027647Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-27 14:34:02 | [dpi/graph-core](https://www.nuget.org/packages/dpi%2Fgraph-core) | 0.1.0 |  | Nodes, edges, paths, as a directed property graph. |
| 2026-12-27 14:34:02 | [dpi/graph-drupal](https://www.nuget.org/packages/dpi%2Fgraph-drupal) | 0.1.0 |  | Drupal, including entities, as a graph for dpi/graph-core. |
| 2026-12-27 14:50:40 | [tales-from-a-dev/shadcn-bundle](https://www.nuget.org/packages/tales-from-a-dev%2Fshadcn-bundle) | v0.1.0 | Romain Monteil | A Symfony form theme for shadcn/ui |
| 2026-12-27 15:06:29 | [martinpavlinovnikolov/laravel-access](https://www.nuget.org/packages/martinpavlinovnikolov%2Flaravel-access) | v0.1.0 | Martin Nikolov | Standalone roles, permissions, and actions for Laravel with optional teams and… |
| 2026-12-27 15:12:36 | [controleonline/sped-gnre](https://www.nuget.org/packages/controleonline%2Fsped-gnre) | v0.0.1 | Matheus Marabesi; Leandro Per… | API para a emissão de guias GNRE para a SEFAZ |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
