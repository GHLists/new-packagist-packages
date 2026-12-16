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

## Latest list — 2026-12-16 02:22 UTC

New packages created between 2026-12-16 01:19 UTC and 2026-12-16 02:22 UTC.

[Full CSV](data/new-packagist-packages-2026-12-16T02-22-28-068755Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-16 01:34:04 | [kalle/pdf](https://www.nuget.org/packages/kalle%2Fpdf) | 0.1.0-alpha2 | kalle/pdf contributors | Alpha PDF generation library for PHP with deterministic output, text, vector dr… |
| 2026-12-16 02:14:22 | [dayemsiddiqui/spinto-php](https://www.nuget.org/packages/dayemsiddiqui%2Fspinto-php) | v0.3.0 |  | A read-only Laravel dashboard for Durable Workflow runs, retries, waits and que… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
