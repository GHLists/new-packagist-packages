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

## Latest list — 2026-12-20 22:19 UTC

New packages created between 2026-12-20 21:22 UTC and 2026-12-20 22:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-20T22-19-49-1083Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-20 21:34:07 | [konkretny/yesframework](https://www.nuget.org/packages/konkretny%2Fyesframework) | 4.0.0 | Marcin Romanowicz | it's very, very simple PHP framework. |
| 2026-12-20 21:55:15 | [tamga/tamga](https://www.nuget.org/packages/tamga%2Ftamga) | v0.1.0 |  | Fast, streaming, dependency-free XLSX writer for PHP with a typed, schema-first… |
| 2026-12-20 22:03:40 | [dlbb/user-list-status](https://www.nuget.org/packages/dlbb%2Fuser-list-status) | v1.0.0 |  | Adds sortable Last Seen and Confirmed columns to the Flarum admin user list. |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
