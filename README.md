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

## Latest list — 2026-12-06 06:20 UTC

New packages created between 2026-12-06 05:22 UTC and 2026-12-06 06:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-06T06-20-58-635693Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-06 05:46:18 | [wuguofeng/webman-fortify](https://www.nuget.org/packages/wuguofeng%2Fwebman-fortify) | v1.0.0 | wuguofeng | Laravel Fortify-style headless authentication for webman 2.x: registration, log… |
| 2026-12-06 06:06:07 | [marciopaiva/infinispan-laravel](https://www.nuget.org/packages/marciopaiva%2Finfinispan-laravel) | v0.1.0 |  | Laravel cache store, atomic locks and session driver, and a PSR-16 cache, for I… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
