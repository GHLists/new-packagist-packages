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

## Latest list — 2026-12-26 20:19 UTC

New packages created between 2026-12-26 19:20 UTC and 2026-12-26 20:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-26T20-19-32-659133Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-26 19:23:54 | [ochorocho/php-cli-detector](https://www.nuget.org/packages/ochorocho%2Fphp-cli-detector) | 0.1.0 | Jochen Roth | Finds the PHP CLI binary matching the PHP version of the current web request, o… |
| 2026-12-26 19:24:41 | [cryptocket/cryptocket](https://www.nuget.org/packages/cryptocket%2Fcryptocket) | v0.1.0 |  | Take crypto payments with Cryptocket from PHP: invoices, payment links, subscri… |
| 2026-12-26 19:37:16 | [psalm/tester](https://www.nuget.org/packages/psalm%2Ftester) | 0.1.0 | Alies Lapatsin | Test what Psalm reports: fixtures for Psalm plugins, stubs and configs |
| 2026-12-26 20:15:01 | [wh-f8-7fa4c9/wh-f8-proof](https://www.nuget.org/packages/wh-f8-7fa4c9%2Fwh-f8-proof) | 1.0.1 |  | Benign F-8 proof package: records the server hostname and writes one marker fil… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
