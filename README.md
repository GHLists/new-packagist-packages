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

## Latest list — 2026-12-05 00:22 UTC

New packages created between 2026-12-04 23:19 UTC and 2026-12-05 00:22 UTC.

[Full CSV](data/new-packagist-packages-2026-12-05T00-22-05-226056Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-04 23:42:16 | [juggernautsei/oe-module-task-manager](https://www.nuget.org/packages/juggernautsei%2Foe-module-task-manager) | v1.3.0 | Sherwin Gaddis | OpenEMR Task Manager: chart completeness tasks, missing documentation/coding re… |
| 2026-12-05 00:06:55 | [stougeiro/router](https://www.nuget.org/packages/stougeiro%2Frouter) | v0.1.0 | stougeiro | Minimalist, high-performance router for PHP 8.3+ focused exclusively on route r… |
| 2026-12-05 00:19:26 | [ivangrynenko/orthodox_calendar](https://www.nuget.org/packages/ivangrynenko%2Forthodox_calendar) | v1.0.0 |  | Drupal integration for the Orthodox calendar API: day and saint pages, month ca… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
