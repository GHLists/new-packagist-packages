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

## Latest list — 2026-11-29 05:20 UTC

New packages created between 2026-11-29 04:20 UTC and 2026-11-29 05:20 UTC.

[Full CSV](data/new-packagist-packages-2026-11-29T05-20-22-205545Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-11-29 04:25:51 | [flareia/laravel-sdk](https://www.nuget.org/packages/flareia%2Flaravel-sdk) | 0.2.6 | FlareIA | Reports exceptions from a Laravel application to a FlareIA instance. |
| 2026-11-29 04:44:45 | [stougeiro/pdo-contract](https://www.nuget.org/packages/stougeiro%2Fpdo-contract) | v0.1.0 | stougeiro | PDO-based database contract: interfaces and enums for a dialect-agnostic model,… |
| 2026-11-29 05:02:37 | [jaizendra-netizen/signal-dedupe-window](https://www.nuget.org/packages/jaizendra-netizen%2Fsignal-dedupe-window) | v1.0.0 | OneGTMLab | PHP CLI and library: collapse repeated buying signals for the same account and… |
| 2026-11-29 05:02:49 | [jaizendra-netizen/reply-label-mix](https://www.nuget.org/packages/jaizendra-netizen%2Freply-label-mix) | v1.0.0 | OneGTMLab | PHP CLI and library: count the labels you gave to email replies, overall and pe… |
| 2026-11-29 05:07:55 | [stougeiro/router-contract](https://www.nuget.org/packages/stougeiro%2Frouter-contract) | v0.1.0 | stougeiro | Minimal, declarative and performance-first routing contracts for PHP. Provides… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
