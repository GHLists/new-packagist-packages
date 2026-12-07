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

## Latest list — 2026-12-07 07:20 UTC

New packages created between 2026-12-07 06:20 UTC and 2026-12-07 07:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-07T07-20-35-776896Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-07 06:49:02 | [maya719/app-ads](https://www.nuget.org/packages/maya719%2Fapp-ads) | v1.0.1 | Maya719 | Database-backed, API-managed app-ads.txt for Laravel, served dynamically at /ap… |
| 2026-12-07 06:49:37 | [lying/vo-mapper](https://www.nuget.org/packages/lying%2Fvo-mapper) | v1.0.1 |  | A Hyperf component that maps #[Vo] annotated DTOs to and from arrays or JSON. |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
