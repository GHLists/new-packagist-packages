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

## Latest list — 2026-12-03 13:22 UTC

New packages created between 2026-12-03 12:20 UTC and 2026-12-03 13:22 UTC.

[Full CSV](data/new-packagist-packages-2026-12-03T13-22-12-064149Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-03 12:22:15 | [digisoul/statamic-cp-branding](https://www.nuget.org/packages/digisoul%2Fstatamic-cp-branding) | v1.0.1 |  | Digisoul branding for the Statamic Control Panel login screen |
| 2026-12-03 12:36:34 | [mishabachkur/laravel-once-run](https://www.nuget.org/packages/mishabachkur%2Flaravel-once-run) | v1.0.0 | Misha Bachkur | Artisan commands that run exactly once during deployment, like migrations for d… |
| 2026-12-03 12:39:41 | [klsoft/yii3-cms-admin-bootstrap5](https://www.nuget.org/packages/klsoft%2Fyii3-cms-admin-bootstrap5) | 1.0.0 |  | This package provides the administrative part of the Yii3 CMS, which is built u… |
| 2026-12-03 12:42:23 | [klsoft/yii3-cms-site-bootstrap5](https://www.nuget.org/packages/klsoft%2Fyii3-cms-site-bootstrap5) | 1.0.0 |  | The package provides a website built using the Bootstrap 5 framework and manage… |
| 2026-12-03 12:44:28 | [klsoft/yii3-cms](https://www.nuget.org/packages/klsoft%2Fyii3-cms) | 1.0.0 |  | A content management system based on the Yii3 framework that uses the Doctrine… |
| 2026-12-03 12:54:39 | [vaersaagod/tortuga-client](https://www.nuget.org/packages/vaersaagod%2Ftortuga-client) | 1.0.0-alpha.1 |  | Reports a Craft site's versions, packages and server state to Tortuga, Værsågod… |
| 2026-12-03 13:11:58 | [alibabacloud/ats-20261111](https://www.nuget.org/packages/alibabacloud%2Fats-20261111) | 1.0.0 | Alibaba Cloud SDK | Alibaba Cloud ATS (20261111) SDK Library for PHP |
| 2026-12-03 13:15:50 | [eii/arqon-redirect](https://www.nuget.org/packages/eii%2Farqon-redirect) | v1.0.0 | Amit Haldar | SEO redirect management for Laravel and Filament. |
| 2026-12-03 13:18:13 | [eugene-erg/peg-parser](https://www.nuget.org/packages/eugene-erg%2Fpeg-parser) | 1.0.0 |  | Parsing expression grammars (PEG) for PHP: PCRE terminals, ordered choice, look… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
