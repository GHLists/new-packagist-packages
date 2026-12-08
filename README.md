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

## Latest list — 2026-12-08 04:20 UTC

New packages created between 2026-12-08 03:20 UTC and 2026-12-08 04:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-08T04-20-36-456226Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-08 03:32:58 | [yaarpool/nativephp-install-referrer](https://www.nuget.org/packages/yaarpool%2Fnativephp-install-referrer) | v0.1.0 |  | Where an Android install came from, for NativePHP Mobile: the Google Play Insta… |
| 2026-12-08 03:45:28 | [sanvalabs/api-response](https://www.nuget.org/packages/sanvalabs%2Fapi-response) | v1.0.0 | Sanvalabs | Consistent JSON responses for Laravel APIs, including validation errors and exc… |
| 2026-12-08 03:55:13 | [areskipeniche/intershield](https://www.nuget.org/packages/areskipeniche%2Fintershield) | v1.0.1 |  | Interface administrativa para CodeIgniter Shield com integração ao AuditLog |
| 2026-12-08 03:57:22 | [adachsoft/job-offer-storage-in-memory](https://www.nuget.org/packages/adachsoft%2Fjob-offer-storage-in-memory) | v0.1.0 |  | In-memory storage implementation for job offer contracts. |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
