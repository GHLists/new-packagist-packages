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

## Latest list — 2026-12-27 03:18 UTC

New packages created between 2026-12-27 02:20 UTC and 2026-12-27 03:18 UTC.

[Full CSV](data/new-packagist-packages-2026-12-27T03-18-56-755645Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-27 02:26:13 | [webmonks/laravel-activitylog](https://www.nuget.org/packages/webmonks%2Flaravel-activitylog) | v1.0.0 | Darshan Baraiya | Records who changed what in your Laravel models, with old and new values, reada… |
| 2026-12-27 02:26:53 | [webmonks/laravel-encrypted-api-logs](https://www.nuget.org/packages/webmonks%2Flaravel-encrypted-api-logs) | v1.0.0 | Darshan Baraiya | Logs incoming and outgoing API calls in Laravel with encrypted bodies, masked s… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
