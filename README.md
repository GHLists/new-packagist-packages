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

## Latest list — 2026-12-29 12:19 UTC

New packages created between 2026-12-29 11:19 UTC and 2026-12-29 12:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-29T12-19-27-351877Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-29 11:25:15 | [therealedatta/laravel-rustrak](https://www.nuget.org/packages/therealedatta%2Flaravel-rustrak) | v0.1.0 |  | Forward browser error reports from Laravel to a private Rustrak receiver |
| 2026-12-29 11:41:17 | [mirror-and-mountain/aeris-foundations](https://www.nuget.org/packages/mirror-and-mountain%2Faeris-foundations) | v1.0.0-beta.1 |  | Extensible Laravel foundations for the Aeris site management portal. |
| 2026-12-29 12:04:42 | [bernskiold/laravel-access-review](https://www.nuget.org/packages/bernskiold%2Flaravel-access-review) | 1.0.0 | Bernskiold; Erik Bernskiöld | Send a periodic access review of a Laravel application. The review shows who ha… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
