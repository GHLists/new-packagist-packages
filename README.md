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

## Latest list — 2026-12-25 23:20 UTC

New packages created between 2026-12-25 22:19 UTC and 2026-12-25 23:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-25T23-20-04-330859Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-25 22:31:04 | [gouveatech/media](https://www.nuget.org/packages/gouveatech%2Fmedia) | v0.1.0 | Angelo Gouvea | Safe image processing and accessible media selection for PHP applications. |
| 2026-12-25 22:37:11 | [seabass/cwrphp](https://www.nuget.org/packages/seabass%2Fcwrphp) | v0.1.0 | Sebastian Wolff | Read, write, validate and convert CISAC Common Works Registration (CWR 2.1, 2.2… |
| 2026-12-25 22:37:50 | [payzucell/payzucell](https://www.nuget.org/packages/payzucell%2Fpayzucell) | 0.1.0 | PayzuCell | SDK oficial PHP da API PayzuCell: planos, linhas, eSIM, portabilidade, cobrança… |
| 2026-12-25 22:41:39 | [epicauth/sdk](https://www.nuget.org/packages/epicauth%2Fsdk) | v0.1.1 | EpicAuth | Official zero-dependency PHP SDK for EpicAuth — licensing, user authentication,… |
| 2026-12-25 23:05:49 | [yii2-extensions/rapira](https://www.nuget.org/packages/yii2-extensions%2Frapira) | 0.1.0 | Wilmer Arambula | Rapira application server runtime for Yii2 applications. |
| 2026-12-25 23:08:45 | [0x15b3f/laravel-crud-kit](https://www.nuget.org/packages/0x15b3f%2Flaravel-crud-kit) | v1.0.2 | Ismail Mohamed | One Artisan command that scaffolds a complete Laravel CRUD module: migration, m… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
