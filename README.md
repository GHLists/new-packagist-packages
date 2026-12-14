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

## Latest list — 2026-12-14 13:18 UTC

New packages created between 2026-12-14 12:20 UTC and 2026-12-14 13:18 UTC.

[Full CSV](data/new-packagist-packages-2026-12-14T13-18-56-630468Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-14 12:51:20 | [nubos/starterkit](https://www.nuget.org/packages/nubos%2Fstarterkit) | v1.92.0 |  | A Laravel starter kit for multi-tenant business applications. Start with teams,… |
| 2026-12-14 12:52:02 | [watza/data-hub-php-adapter-bundle](https://www.nuget.org/packages/watza%2Fdata-hub-php-adapter-bundle) | v0.1 | Henri Faust | Pimcore Data Hub adapter that runs PHP export code stored in Data Hub configura… |
| 2026-12-14 13:08:24 | [sanvalabs/bd-locations](https://www.nuget.org/packages/sanvalabs%2Fbd-locations) | v1.0.0 | Sanvalabs | Bangladesh divisions, districts and upazilas for Laravel, with Bangla names, El… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
