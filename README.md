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

## Latest list — 2026-12-12 06:21 UTC

New packages created between 2026-12-12 05:21 UTC and 2026-12-12 06:21 UTC.

[Full CSV](data/new-packagist-packages-2026-12-12T06-21-37-326307Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-12 05:41:32 | [tualo/ds-pivot-panel](https://www.nuget.org/packages/tualo%2Fds-pivot-panel) | 1.0.2 |  | Local Ext JS Classic pivot panel for Tualo datasets |
| 2026-12-12 05:59:44 | [erfanvahabpour/api-response-viewer](https://www.nuget.org/packages/erfanvahabpour%2Fapi-response-viewer) | v0.1.0 | Erfan Vahabpour | A Laravel package for readable HTML API responses with automatic JSON content n… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
