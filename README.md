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

## Latest list — 2026-12-28 01:20 UTC

New packages created between 2026-12-28 00:19 UTC and 2026-12-28 01:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-28T01-20-05-356242Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-28 00:27:31 | [biin2013/laravel-farm-base-api](https://www.nuget.org/packages/biin2013%2Flaravel-farm-base-api) | 1.0.0 | biin2013 | Farm base API module package built on biin2013/laravel-api. |
| 2026-12-28 00:49:52 | [supercorp-ai/supercov](https://www.nuget.org/packages/supercorp-ai%2Fsupercov) | v5.3.0 |  | Test coverage, test by test: lines, branches and MC/DC of PHPUnit, Pest and Par… |
| 2026-12-28 00:50:00 | [otaqq/chunked-import](https://www.nuget.org/packages/otaqq%2Fchunked-import) | v0.1.0 | otaqq | Long imports without a queue worker: the browser drives one short request per c… |
| 2026-12-28 01:15:00 | [ampedradio/song-library](https://www.nuget.org/packages/ampedradio%2Fsong-library) | v0.1.0 | Bill Condo | Remembers the songs a radio station or stream plays, so that each one is only l… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
