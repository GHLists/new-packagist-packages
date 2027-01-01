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

## Latest list — 2027-01-01 11:20 UTC

New packages created between 2027-01-01 10:21 UTC and 2027-01-01 11:20 UTC.

[Full CSV](data/new-packagist-packages-2027-01-01T11-20-10-096785Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2027-01-01 10:34:19 | [zivyaa/cpaas](https://www.nuget.org/packages/zivyaa%2Fcpaas) | v0.1.0 |  | Zivyaa CPaaS for PHP: email and WhatsApp from your own server |
| 2027-01-01 10:34:53 | [wago-id/php-sdk](https://www.nuget.org/packages/wago-id%2Fphp-sdk) | v2.0.1 |  | Official PHP SDK for WAGO Payment ID |
| 2027-01-01 10:48:08 | [quransource/adhan](https://www.nuget.org/packages/quransource%2Fadhan) | v0.1.9 |  | Islamic prayer times, Qibla direction, and Sun and Moon calculations |
| 2027-01-01 11:06:55 | [advancedynamic/laravel-pdf](https://www.nuget.org/packages/advancedynamic%2Flaravel-pdf) | v0.1.0 | Galih Lasahido | PDF for Laravel: Blade views and HTML to PDF, signing, forms, encryption, mergi… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
