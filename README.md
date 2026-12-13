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

## Latest list — 2026-12-13 19:22 UTC

New packages created between 2026-12-13 18:21 UTC and 2026-12-13 19:22 UTC.

[Full CSV](data/new-packagist-packages-2026-12-13T19-22-26-929859Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-13 18:22:40 | [gemvc/mesh-registry](https://www.nuget.org/packages/gemvc%2Fmesh-registry) | 0.1.0 | Ali Khorsandfard | Authenticated service registration and verified discovery for GEMVC Mesh. |
| 2026-12-13 18:40:32 | [abdur-rahaman/laravel-pagebuilder](https://www.nuget.org/packages/abdur-rahaman%2Flaravel-pagebuilder) | 1.2.0 | Abdur Rahaman | Elementor-style visual page builder for Laravel applications |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
