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

## Latest list — 2026-12-09 22:18 UTC

New packages created between 2026-12-09 21:18 UTC and 2026-12-09 22:18 UTC.

[Full CSV](data/new-packagist-packages-2026-12-09T22-18-54-04557Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-09 21:34:29 | [notonza/php-uriex](https://www.nuget.org/packages/notonza%2Fphp-uriex) | v1.0.0 | Kangin Kim | Component-oriented URI manipulation for PHP. |
| 2026-12-09 21:49:19 | [sldx/sldx-api](https://www.nuget.org/packages/sldx%2Fsldx-api) | v1.1.0 | SLDX Tech | SDK oficial em PHP para a SLDX API (Cotações B3, demonstrações financeiras CVM… |
| 2026-12-09 22:11:28 | [cgoit/contao-tippspiel-bundle](https://www.nuget.org/packages/cgoit%2Fcontao-tippspiel-bundle) | v0.9.0 | Carsten Götzinger | Football prediction game for Contao: predictions, rankings, tables, scoring, bo… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
