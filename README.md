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

## Latest list — 2026-12-07 05:20 UTC

New packages created between 2026-12-07 04:21 UTC and 2026-12-07 05:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-07T05-20-43-29226Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-07 04:55:42 | [impulsemail/impulsemail-php](https://www.nuget.org/packages/impulsemail%2Fimpulsemail-php) | v0.1.0 | Practical Objects, LLC dba Im… | Official zero-dependency PHP 8.1+ SDK for the ImpulseMail HTTP API and signed w… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
