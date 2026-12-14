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

## Latest list — 2026-12-14 02:18 UTC

New packages created between 2026-12-14 01:20 UTC and 2026-12-14 02:18 UTC.

[Full CSV](data/new-packagist-packages-2026-12-14T02-18-40-126978Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-14 01:42:03 | [iboxs/iboxs-bus](https://www.nuget.org/packages/iboxs%2Fiboxs-bus) | 1.0.0 | itlattice |  |
| 2026-12-14 01:44:17 | [copytop/laravel-copytop](https://www.nuget.org/packages/copytop%2Flaravel-copytop) | v0.1.0 | copy.top | Live crypto data for Laravel from copy.top: what top traders buy and sell on fo… |
| 2026-12-14 01:46:49 | [ventipay/ventipay-php](https://www.nuget.org/packages/ventipay%2Fventipay-php) | v0.1.0 | Venti | Librería oficial de Venti para PHP |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
