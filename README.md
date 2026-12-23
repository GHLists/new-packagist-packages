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

## Latest list — 2026-12-23 14:22 UTC

New packages created between 2026-12-23 13:21 UTC and 2026-12-23 14:22 UTC.

[Full CSV](data/new-packagist-packages-2026-12-23T14-22-23-398926Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-23 13:22:39 | [christopheraseidl/laravel-email-composer](https://www.nuget.org/packages/christopheraseidl%2Flaravel-email-composer) | v1.0.0 | Chris Seidl | A simple Laravel package to compose email drafts and send to recipients. |
| 2026-12-23 13:32:05 | [eugeneerg/preparer-pdo](https://www.nuget.org/packages/eugeneerg%2Fpreparer-pdo) | 0.1.0 | EugeneErg | Runs eugeneerg/preparer queries on PDO: PostgreSQL and MySQL, nested transactio… |
| 2026-12-23 13:50:49 | [abdulwahhabkhan/react-compact-ui](https://www.nuget.org/packages/abdulwahhabkhan%2Freact-compact-ui) | v0.1.0 |  | The skeleton application for the Laravel framework. |
| 2026-12-23 14:06:13 | [nikba/laravel-999](https://www.nuget.org/packages/nikba%2Flaravel-999) | v1.1.0 |  | Publish and synchronize Laravel listings with the 999.md Partners API |
| 2026-12-23 14:10:57 | [arkatek/filament-schema-org](https://www.nuget.org/packages/arkatek%2Ffilament-schema-org) | v1.0.0 | Raka Haikal | Visual JSON-LD & Structured Data Studio for Filament v5, powered by spatie/sche… |
| 2026-12-23 14:15:09 | [eugene-erg/auths](https://www.nuget.org/packages/eugene-erg%2Fauths) | v0.1.0 |  | Framework-agnostic authentication core: proves that a person owns an address, b… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
