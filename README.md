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

## Latest list — 2026-12-24 09:19 UTC

New packages created between 2026-12-24 08:21 UTC and 2026-12-24 09:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-24T09-19-11-621811Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-24 08:27:10 | [prolaxu/flutter-php](https://www.nuget.org/packages/prolaxu%2Fflutter-php) | v0.1.0 | Laxman Adhikari | Write Flutter pages in PHP. One page of an app you already have, or the whole a… |
| 2026-12-24 08:27:10 | [prolaxu/pixavel](https://www.nuget.org/packages/prolaxu%2Fpixavel) | v0.1.0 | Laxman Adhikari | Write Flutter pages in PHP. One page of an app you already have, or the whole a… |
| 2026-12-24 08:27:37 | [diepxuan/laravel-catalog](https://www.nuget.org/packages/diepxuan%2Flaravel-catalog) | 3.6.1 | Tran Ngoc Duc | Catalog package for DXPanel |
| 2026-12-24 08:43:40 | [jc-it/yii2-oauth2-server](https://www.nuget.org/packages/jc-it%2Fyii2-oauth2-server) | v2.0.0 | Joey Claessen | The PHP League OAuth2 Server implementation for Yii2 |
| 2026-12-24 08:55:46 | [skrynya/laravel-background-tasks](https://www.nuget.org/packages/skrynya%2Flaravel-background-tasks) | 2026.12.1 | Serhii Nekhaienko | Declarative Laravel background tasks, execution history, progress and scoped AP… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
