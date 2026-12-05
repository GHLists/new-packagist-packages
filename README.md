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

## Latest list — 2026-12-05 23:22 UTC

New packages created between 2026-12-05 22:20 UTC and 2026-12-05 23:22 UTC.

[Full CSV](data/new-packagist-packages-2026-12-05T23-22-02-798491Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-05 22:37:21 | [studeo/content-inertia-vue](https://www.nuget.org/packages/studeo%2Fcontent-inertia-vue) | v0.1.0 |  | Inertia.js + Vue 3 dual-mode renderer and visual editor for studeo/content. |
| 2026-12-05 22:37:21 | [studeo/content-livewire](https://www.nuget.org/packages/studeo%2Fcontent-livewire) | v0.1.0 |  | Livewire 4 dual-mode renderer and visual editor for studeo/content. |
| 2026-12-05 22:50:09 | [iexexchanger/exchanger-sdk-php](https://www.nuget.org/packages/iexexchanger%2Fexchanger-sdk-php) | v0.1.0 |  | PHP client for the iEXExchanger Public API. |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
