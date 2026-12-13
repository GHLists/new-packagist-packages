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

## Latest list — 2026-12-13 07:22 UTC

New packages created between 2026-12-13 06:19 UTC and 2026-12-13 07:22 UTC.

[Full CSV](data/new-packagist-packages-2026-12-13T07-22-12-666754Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-13 06:30:51 | [se7enxweb/exppackagestats](https://www.nuget.org/packages/se7enxweb%2Fexppackagestats) | v1.0.0 | 7x | Package download statistics for Exponential: every npm package of a maintainer… |
| 2026-12-13 06:35:39 | [cpt-treeds/seat-pi-management](https://www.nuget.org/packages/cpt-treeds%2Fseat-pi-management) | 0.1.0 | Cpt Treeds | Corporation and alliance Planetary Industry management for SeAT 5 |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
