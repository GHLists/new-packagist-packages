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

## Latest list — 2026-12-30 15:23 UTC

New packages created between 2026-12-30 14:19 UTC and 2026-12-30 15:23 UTC.

[Full CSV](data/new-packagist-packages-2026-12-30T15-23-51-241014Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-30 14:29:53 | [p5ych0/email-validator](https://www.nuget.org/packages/p5ych0%2Femail-validator) | v0.1.2 | Kostiantyn Karnasevych | Laravel email validator for PHP with disposable email detection, Unicode spoof… |
| 2026-12-30 14:31:31 | [tiny-blocks/money](https://www.nuget.org/packages/tiny-blocks%2Fmoney) | 1.0.0 | Gustavo Freze de Araujo Santos | Immutable money for PHP, with exact arithmetic, explicit rounding, and amounts… |
| 2026-12-30 14:32:29 | [mel/modular-installer](https://www.nuget.org/packages/mel%2Fmodular-installer) | v1.0.4 | Rommel Ramos | A Laravel package for building modular monolith applications with Artisan comma… |
| 2026-12-30 14:36:10 | [crudkit/file-bundle](https://www.nuget.org/packages/crudkit%2Ffile-bundle) | v1.0.0 |  | Files for CrudKit: an image library for the back-office, and files encrypted in… |
| 2026-12-30 14:37:11 | [loki/magento2-admin-customer-group](https://www.nuget.org/packages/loki%2Fmagento2-admin-customer-group) | 0.1.0 |  | Customer Groups grid in the Magento Admin Panel built with Loki Admin Components |
| 2026-12-30 14:40:53 | [stijnhau/achievement-bundle](https://www.nuget.org/packages/stijnhau%2Fachievement-bundle) | v0.1.0 |  | Achievements for Symfony games: unlocked once, by hand or when progress reaches… |
| 2026-12-30 14:50:22 | [blax-software/laravel-files](https://www.nuget.org/packages/blax-software%2Flaravel-files) | v0.1.0 | Fabian Wagner; Blax Software | Universal Laravel file management system — upload, optimize, serve, and attach… |
| 2026-12-30 14:58:31 | [blax-software/laravel-addresses](https://www.nuget.org/packages/blax-software%2Flaravel-addresses) | v0.1.0 | Fabian Wagner; Blax Software | Universal Laravel address management system — from rural coordinates to skyscra… |
| 2026-12-30 15:00:18 | [blax-software/laravel-roles](https://www.nuget.org/packages/blax-software%2Flaravel-roles) | v0.1.0 | Fabian Wagner; Blax Software | Laravel roles and permission system |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
