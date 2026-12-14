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

## Latest list — 2026-12-14 16:19 UTC

New packages created between 2026-12-14 15:20 UTC and 2026-12-14 16:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-14T16-19-18-325968Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-14 15:20:48 | [motownict/ux-datepicker](https://www.nuget.org/packages/motownict%2Fux-datepicker) | v0.1.0 | Motown ICT | A themeable date picker that enhances a native date input: Stimulus controller,… |
| 2026-12-14 15:20:48 | [motownict/ux-dropdown](https://www.nuget.org/packages/motownict%2Fux-dropdown) | v0.1.0 | Motown ICT | A themeable dropdown that enhances a native select: Stimulus controller, styles… |
| 2026-12-14 15:37:09 | [mizbanha/filament-media-library](https://www.nuget.org/packages/mizbanha%2Ffilament-media-library) | v2.0.0 | Mizbanha | A complete media library for Filament with folders, tags, uploads, image editin… |
| 2026-12-14 15:40:34 | [ostrel-php/eyrie](https://www.nuget.org/packages/ostrel-php%2Feyrie) | v0.1.0 | XuruDragon | LINQ-style ORM for PHP: typed queries written as closures, translated to SQL |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
