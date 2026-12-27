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

## Latest list — 2026-12-27 11:19 UTC

New packages created between 2026-12-27 10:19 UTC and 2026-12-27 11:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-27T11-19-28-668247Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-27 10:21:09 | [thamey/cakephp-jmap](https://www.nuget.org/packages/thamey%2Fcakephp-jmap) | v0.1.0-beta |  | JMAP email transport implementation for CakePHP 5 |
| 2026-12-27 10:57:25 | [spirket/laravel-card-to-card](https://www.nuget.org/packages/spirket%2Flaravel-card-to-card) | v0.1.0 | Morteza Negahi | Card to card payments for Laravel that confirm themselves from the bank's depos… |
| 2026-12-27 10:59:58 | [skrynya/laravel-system-info](https://www.nuget.org/packages/skrynya%2Flaravel-system-info) | 2026.12.1 | Serhii Nekhaienko | Typed, read-only system diagnostics and extensible health probes for Laravel. |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
