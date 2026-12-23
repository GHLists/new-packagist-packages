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

## Latest list — 2026-12-23 07:23 UTC

New packages created between 2026-12-23 06:21 UTC and 2026-12-23 07:23 UTC.

[Full CSV](data/new-packagist-packages-2026-12-23T07-23-14-850181Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-23 06:27:08 | [eugene-erg/assert-env](https://www.nuget.org/packages/eugene-erg%2Fassert-env) | v0.1.0 |  | Settings from the environment by eugene-erg/assert: a class says which variable… |
| 2026-12-23 06:29:17 | [ossomaster/centinela](https://www.nuget.org/packages/ossomaster%2Fcentinela) | v1.0.0 |  | Reporta los errores de una aplicación Laravel a Centinela. |
| 2026-12-23 07:05:49 | [xgdd1988/webman-sensitive](https://www.nuget.org/packages/xgdd1988%2Fwebman-sensitive) | 0.1 | isszz | Webman 敏感词检测，过滤，标记 |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
