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

## Latest list — 2026-12-05 14:22 UTC

New packages created between 2026-12-05 13:21 UTC and 2026-12-05 14:22 UTC.

[Full CSV](data/new-packagist-packages-2026-12-05T14-22-31-657021Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-05 13:28:59 | [northbridgenet/xmas](https://www.nuget.org/packages/northbridgenet%2Fxmas) | 1.3.0 |  | Festive Christmas animations, falling snow, and holiday modal for TYPO3 v12/v13… |
| 2026-12-05 13:47:31 | [chrisoprea/laravel-polyglot](https://www.nuget.org/packages/chrisoprea%2Flaravel-polyglot) | v0.1.0 | Cristian Oprea | Move a Laravel monolith to Go and Rust one operation at a time, behind protobuf… |
| 2026-12-05 13:50:59 | [yurba/cmf](https://www.nuget.org/packages/yurba%2Fcmf) | 1.1.0 | Yurba Studio | YurbaCMF: a lightweight, dependency-free auto-CRUD content management framework… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
