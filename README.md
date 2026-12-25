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

## Latest list — 2026-12-25 01:21 UTC

New packages created between 2026-12-25 00:19 UTC and 2026-12-25 01:21 UTC.

[Full CSV](data/new-packagist-packages-2026-12-25T01-21-48-587115Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-25 00:19:53 | [rabpack/livewire-page-builder](https://www.nuget.org/packages/rabpack%2Flivewire-page-builder) | v1.0.0 | Elearnac | Registry-driven, drag-and-drop Livewire page builder for Laravel with Tailwind… |
| 2026-12-25 00:35:41 | [lehudiya/severus](https://www.nuget.org/packages/lehudiya%2Fseverus) | v0.1.2 | lehudiya | Stricter defaults for your Laravel applications. |
| 2026-12-25 00:54:48 | [garchicms/garchi-sdk-php](https://www.nuget.org/packages/garchicms%2Fgarchi-sdk-php) | v1.0.7 | Aditya Kadam | A PHP SDK wrapper for the Garchi CMS API |
| 2026-12-25 01:00:10 | [uams-web/aether-carddav](https://www.nuget.org/packages/uams-web%2Faether-carddav) | v0.1.0 | UAMS Web Services; Josh Daugh… | Live-synced people-directory contacts over CardDAV, evaluated and built as a St… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
