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

## Latest list — 2027-01-01 04:20 UTC

New packages created between 2027-01-01 03:20 UTC and 2027-01-01 04:20 UTC.

[Full CSV](data/new-packagist-packages-2027-01-01T04-20-07-720694Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2027-01-01 03:41:39 | [fabrricemud/laravel-starter-kit](https://www.nuget.org/packages/fabrricemud%2Flaravel-starter-kit) | 0.1 |  | The skeleton application for the Laravel framework. |
| 2027-01-01 03:48:08 | [adachsoft/project-metrics-dead-code](https://www.nuget.org/packages/adachsoft%2Fproject-metrics-dead-code) | v0.1.0 | Arkadiusz Adach | Dead code metrics for adachsoft/project-metrics, measured with PHPStan and ship… |
| 2027-01-01 04:02:33 | [diepxuan/laravel-catalog](https://www.nuget.org/packages/diepxuan%2Flaravel-catalog) | 5.8.0 | Tran Ngoc Duc | Catalog package for DXPanel |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
