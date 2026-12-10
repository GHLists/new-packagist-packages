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

## Latest list — 2026-12-10 02:21 UTC

New packages created between 2026-12-10 01:22 UTC and 2026-12-10 02:21 UTC.

[Full CSV](data/new-packagist-packages-2026-12-10T02-21-07-413568Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-10 01:27:35 | [offline-agency/php-shapefile](https://www.nuget.org/packages/offline-agency%2Fphp-shapefile) | v1.0.0 | Gaspare Sganga; Offline Agency | Framework-independent PHP library to read and write ESRI Shapefiles, compatible… |
| 2026-12-10 01:39:42 | [adrum/laravel-passport-oidc](https://www.nuget.org/packages/adrum%2Flaravel-passport-oidc) | v0.1.0 |  | OpenID Connect for Laravel Passport: ID tokens, claims by scope, discovery, use… |
| 2026-12-10 02:12:07 | [dotbonzaga/php-utils](https://www.nuget.org/packages/dotbonzaga%2Fphp-utils) | v0.1.0 | dotbonzaga | A lightweight set of PHP utilities focused on handling repetitive, day-to-day t… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
