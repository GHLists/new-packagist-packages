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

## Latest list — 2026-12-30 21:22 UTC

New packages created between 2026-12-30 20:21 UTC and 2026-12-30 21:22 UTC.

[Full CSV](data/new-packagist-packages-2026-12-30T21-22-39-869559Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-30 20:44:08 | [paymegate/paymegate-php](https://www.nuget.org/packages/paymegate%2Fpaymegate-php) | v1.0.0 |  | Accept card and crypto payments with Paymegate: create orders and verify signed… |
| 2026-12-30 20:58:55 | [pedrohrigolin/img-converter](https://www.nuget.org/packages/pedrohrigolin%2Fimg-converter) | v1.0.0 | Pedro Rigolin | Image and PDF converter for PHP using Imagick or GD. |
| 2026-12-30 21:01:21 | [jan-wieland/pim-flex](https://www.nuget.org/packages/jan-wieland%2Fpim-flex) | v1.0.0 |  | Pimcore Area Bricks Bundle |
| 2026-12-30 21:11:45 | [forumwright/readme](https://www.nuget.org/packages/forumwright%2Freadme) | 0.1.0 | Forumwright | Paste the address of a code project while you write, and bring in its README as… |
| 2026-12-30 21:12:09 | [firstlightui/local-speech](https://www.nuget.org/packages/firstlightui%2Flocal-speech) | 1.0.0-beta2 |  | On-device speech recognition for NativePHP Mobile on iOS and Android. |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
