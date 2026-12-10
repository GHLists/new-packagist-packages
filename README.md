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

## Latest list — 2026-12-10 12:21 UTC

New packages created between 2026-12-10 11:21 UTC and 2026-12-10 12:21 UTC.

[Full CSV](data/new-packagist-packages-2026-12-10T12-21-03-599282Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-10 11:46:31 | [dg-fuadmhnr/filament-audit-trail](https://www.nuget.org/packages/dg-fuadmhnr%2Ffilament-audit-trail) | v1.0.1 | dg-fuadmhnr | Audit Trail plugin for Filament with IP/User-Agent context capture, safe JSON d… |
| 2026-12-10 12:07:39 | [php-concept/component-health](https://www.nuget.org/packages/php-concept%2Fcomponent-health) | v1.0.4 |  | Concept component — health checks (CLI + JSON /health endpoints) |
| 2026-12-10 12:08:23 | [php-concept/component-debug-bar](https://www.nuget.org/packages/php-concept%2Fcomponent-debug-bar) | v1.0.4 |  | Concept component — PHP Debug Bar for HTML responses (dev) |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
