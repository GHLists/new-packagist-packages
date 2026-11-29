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

## Latest list — 2026-11-29 21:19 UTC

New packages created between 2026-11-29 20:22 UTC and 2026-11-29 21:19 UTC.

[Full CSV](data/new-packagist-packages-2026-11-29T21-19-39-353641Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-11-29 20:22:34 | [mettr/laravel](https://www.nuget.org/packages/mettr%2Flaravel) | v0.1.1 |  | Send a Laravel app's page views, events, errors and sign-ins to mettr, live |
| 2026-11-29 20:27:20 | [haztakki-yritys/guppi](https://www.nuget.org/packages/haztakki-yritys%2Fguppi) | v0.1 |  | Guppi is a friendly command line for deploying applications with Kamal. It runs… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
