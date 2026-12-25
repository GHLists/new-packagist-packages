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

## Latest list — 2026-12-25 20:22 UTC

New packages created between 2026-12-25 19:20 UTC and 2026-12-25 20:22 UTC.

[Full CSV](data/new-packagist-packages-2026-12-25T20-22-27-063394Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-25 19:21:53 | [prebit/prebit-php](https://www.nuget.org/packages/prebit%2Fprebit-php) | v0.1.0 | Prebit | Prebit's official PHP package: read and change a Prebit store with one access t… |
| 2026-12-25 19:28:18 | [gouveatech/dashboards](https://www.nuget.org/packages/gouveatech%2Fdashboards) | v0.1.0 | Angelo Gouvea | Composable, server-rendered PHP dashboards with optional lazy UI Live widgets. |
| 2026-12-25 20:10:29 | [bfsgradar/laravel-widerrufsbutton](https://www.nuget.org/packages/bfsgradar%2Flaravel-widerrufsbutton) | v1.0.0 | BFSG-Radar | Laravel: Widerrufsbutton nach § 356a BGB mit barrierefreiem Formular, Speicheru… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
