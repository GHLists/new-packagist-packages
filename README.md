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

## Latest list — 2026-12-19 05:19 UTC

New packages created between 2026-12-19 04:23 UTC and 2026-12-19 05:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-19T05-19-29-867749Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-19 04:32:21 | [psr-components/cache](https://www.nuget.org/packages/psr-components%2Fcache) | 0.10.0 |  | PSR-6 cache pools for PHP 8.5 (memory, filesystem, APCu) with tags, stampede pr… |
| 2026-12-19 04:32:21 | [psr-components/simple-cache](https://www.nuget.org/packages/psr-components%2Fsimple-cache) | 0.10.0 |  | A PSR-16 simple cache for PHP 8.5 over any PSR-6 pool, with a fake. |
| 2026-12-19 04:41:43 | [copper/plane](https://www.nuget.org/packages/copper%2Fplane) | v0.0.1 |  | Copper Plane placeholder package to reserve the copper vendor namespace on Pack… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
