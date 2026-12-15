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

## Latest list — 2026-12-15 20:19 UTC

New packages created between 2026-12-15 19:21 UTC and 2026-12-15 20:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-15T20-19-13-468646Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-15 19:30:36 | [ucf/ucf-content-blocks-plugin](https://www.nuget.org/packages/ucf%2Fucf-content-blocks-plugin) | 1.0.0-alpha.1 | UCF Web Communications | General content blocks for UCF sites, built from the UCF React component librar… |
| 2026-12-15 19:32:44 | [ucf/ucf-degree-blocks-plugin](https://www.nuget.org/packages/ucf%2Fucf-degree-blocks-plugin) | 1.0.0-alpha.1 | UCF Web Communications | Degree journey blocks for UCF sites, built from the UCF React component library… |
| 2026-12-15 19:33:23 | [rovexo/cbx-lib](https://www.nuget.org/packages/rovexo%2Fcbx-lib) | 4.0.1 | Rovexo SIA | CBX — web-based product configurator and ecommerce application. |
| 2026-12-15 19:37:53 | [druidvav/essentials-bundle](https://www.nuget.org/packages/druidvav%2Fessentials-bundle) | v3.5.1 |  |  |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
