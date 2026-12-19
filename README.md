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

## Latest list — 2026-12-19 23:23 UTC

New packages created between 2026-12-19 22:22 UTC and 2026-12-19 23:23 UTC.

[Full CSV](data/new-packagist-packages-2026-12-19T23-23-13-745492Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-19 22:40:14 | [kynx/true-async-process](https://www.nuget.org/packages/kynx%2Ftrue-async-process) | 0.2.0 | Matt Kynaston | Pipe a processes input and output to TrueAsync channels |
| 2026-12-19 22:40:43 | [legaci/installer](https://www.nuget.org/packages/legaci%2Finstaller) | v0.1.0 |  | Create Legaci apps with `legaci new`. |
| 2026-12-19 22:49:05 | [berramou/bare](https://www.nuget.org/packages/berramou%2Fbare) | v0.1.0 | berramou | A lightweight and minimalistic PHP framework for building web applications with… |
| 2026-12-19 23:17:18 | [tangible/wp-package-translations](https://www.nuget.org/packages/tangible%2Fwp-package-translations) | 0.1.0 |  | Translates the strings of Composer packages bundled in a WordPress plugin from… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
