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

## Latest list — 2026-12-29 01:19 UTC

New packages created between 2026-12-29 00:20 UTC and 2026-12-29 01:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-29T01-19-16-583819Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-29 00:29:14 | [transcriptyt/client](https://www.nuget.org/packages/transcriptyt%2Fclient) | v0.1.0 |  | YouTube transcripts from your own machine, with an opt-in fallback to the Trans… |
| 2026-12-29 00:44:25 | [medox/laravel-sendit](https://www.nuget.org/packages/medox%2Flaravel-sendit) | v1.0.1 | Mohammed Elabidi | Laravel client for the Sendit.ma delivery API (Morocco): parcels, cities, label… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
