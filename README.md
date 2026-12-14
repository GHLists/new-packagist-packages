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

## Latest list — 2026-12-14 09:21 UTC

New packages created between 2026-12-14 08:20 UTC and 2026-12-14 09:21 UTC.

[Full CSV](data/new-packagist-packages-2026-12-14T09-21-07-90106Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-14 08:34:09 | [smartteachcn/flarum-style-manager](https://www.nuget.org/packages/smartteachcn%2Fflarum-style-manager) | v0.1.0 | SmartTeachCN; unDefFtr | Edit, reorder and share CSS and Less styles for the forum and admin panel. |
| 2026-12-14 08:36:58 | [adachsoft/secrets-keeper-sink-site-settings](https://www.nuget.org/packages/adachsoft%2Fsecrets-keeper-sink-site-settings) | v0.1.1 | Arkadiusz Adach | A Secrets Keeper sink for writing and removing secrets through a remote Site Se… |
| 2026-12-14 08:57:47 | [magento/magento-zf-filter](https://www.nuget.org/packages/magento%2Fmagento-zf-filter) | 1.0.0 |  | Programmatically filter and normalize data and files |
| 2026-12-14 09:00:23 | [quochao5622/laravel-validation-vn](https://www.nuget.org/packages/quochao5622%2Flaravel-validation-vn) | v2.0.0 | quochao5622; Vuong Xuong Minh | Laravel validation rules for Vietnam-specific data: mobile, land line, ID numbe… |
| 2026-12-14 09:10:09 | [taketool/siteforms](https://www.nuget.org/packages/taketool%2Fsiteforms) | 1.0.0 | Martin Keller | Stores EXT:form database forms on the root page of their site, prefixes form id… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
