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

## Latest list — 2026-12-03 12:20 UTC

New packages created between 2026-12-03 11:22 UTC and 2026-12-03 12:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-03T12-20-45-848184Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-03 11:25:46 | [nubos/starterkit](https://www.nuget.org/packages/nubos%2Fstarterkit) | v1.70.0 |  | A Laravel starter kit for multi-tenant business applications. Start with teams,… |
| 2026-12-03 11:40:31 | [tualo/report-export](https://www.nuget.org/packages/tualo%2Freport-export) | 1.0.4 |  | Buchhaltungsexport für Tualo Office |
| 2026-12-03 11:55:22 | [denetorus/galaxy-application](https://www.nuget.org/packages/denetorus%2Fgalaxy-application) | v0.1.0 |  | Runs an application through ordered stages and returns a shared result. Use it… |
| 2026-12-03 12:14:52 | [klsoft/yii3-cms-admin-bootstrap5](https://www.nuget.org/packages/klsoft%2Fyii3-cms-admin-bootstrap5) | 1.0.0 |  | This package provides the administrative part of the Yii3 CMS, which is built u… |
| 2026-12-03 12:16:01 | [klsoft/yii3-cms-site-bootstrap5](https://www.nuget.org/packages/klsoft%2Fyii3-cms-site-bootstrap5) | 1.0.0 |  | The package provides a website built using the Bootstrap 5 framework and manage… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
