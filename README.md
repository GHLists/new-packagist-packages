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

## Latest list — 2026-12-24 08:21 UTC

New packages created between 2026-12-24 07:20 UTC and 2026-12-24 08:21 UTC.

[Full CSV](data/new-packagist-packages-2026-12-24T08-21-34-028777Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-24 07:22:57 | [bherila/ui](https://www.nuget.org/packages/bherila%2Fui) | v0.1.0 |  | Shared look and Blade components for BWH applications. |
| 2026-12-24 07:29:53 | [tientryteam/tientry](https://www.nuget.org/packages/tientryteam%2Ftientry) | 1.13.2 | Plamen Petkov | Tientry - Wallet-ready tickets for TYPO3 events: registers Powermail form submi… |
| 2026-12-24 07:43:16 | [1tomany/saas-bundle](https://www.nuget.org/packages/1tomany%2Fsaas-bundle) | v0.0.1 | Vic Cherubini | Symfony bundle for building SaaS applications |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
