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

## Latest list — 2026-12-22 06:19 UTC

New packages created between 2026-12-22 05:19 UTC and 2026-12-22 06:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-22T06-19-46-639444Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-22 05:55:57 | [edulazaro/affiliaterex-sdk](https://www.nuget.org/packages/edulazaro%2Faffiliaterex-sdk) | 1.0.0 | Edu Lazaro | The official PHP client for the AffiliateRex affiliate program API. |
| 2026-12-22 05:59:58 | [adachsoft/secrets-keeper-generator-auth-password](https://www.nuget.org/packages/adachsoft%2Fsecrets-keeper-generator-auth-password) | v0.1.0 | Arkadiusz Adach | Generates and manages delegated account passwords through an Auth API. |
| 2026-12-22 06:07:35 | [ruvelo/laravel-imagecache](https://www.nuget.org/packages/ruvelo%2Flaravel-imagecache) | v1.0.0 | François Bultez | Cached image templates and Image::cache() for Laravel 12 and 13: a drop-in succ… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
