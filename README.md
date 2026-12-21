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

## Latest list — 2026-12-21 03:20 UTC

New packages created between 2026-12-21 02:20 UTC and 2026-12-21 03:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-21T03-20-13-720521Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-21 02:28:43 | [afiqiqmal/malaysia-statutory-files](https://www.nuget.org/packages/afiqiqmal%2Fmalaysia-statutory-files) | v0.1.0 | Hafiq | Writes the monthly text files a Malaysian employer uploads: EPF Form A, PERKESO… |
| 2026-12-21 02:31:03 | [aldyimam03/coretax-xml](https://www.nuget.org/packages/aldyimam03%2Fcoretax-xml) | v0.2.0 |  | Membuat XML impor Faktur Pajak Keluaran Coretax dari data faktur, dengan angka… |
| 2026-12-21 02:32:58 | [php-mpf/mpf](https://www.nuget.org/packages/php-mpf%2Fmpf) | v3.0.4 | YK Low | MPF PHP Framework - a modern, lightweight PHP framework |
| 2026-12-21 02:54:08 | [wearepixel/laravel-australia](https://www.nuget.org/packages/wearepixel%2Flaravel-australia) | v1.0.0 | Pixel | Australian validation rules and business helpers for Laravel: ABN, ACN, TFN, BS… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
