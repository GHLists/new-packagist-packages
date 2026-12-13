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

## Latest list — 2026-12-13 09:20 UTC

New packages created between 2026-12-13 08:18 UTC and 2026-12-13 09:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-13T09-20-30-119447Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-13 08:54:44 | [buildwithnam/filament-b2b-pricing](https://www.nuget.org/packages/buildwithnam%2Ffilament-b2b-pricing) | v0.1.0 | Nam Hoang | Model-agnostic B2B pricing for Laravel and Filament: customer groups, price lis… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
