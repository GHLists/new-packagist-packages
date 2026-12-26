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

## Latest list — 2026-12-26 02:23 UTC

New packages created between 2026-12-26 01:21 UTC and 2026-12-26 02:23 UTC.

[Full CSV](data/new-packagist-packages-2026-12-26T02-23-22-355891Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-26 01:21:25 | [baxpay/baxpay_php_sdk](https://www.nuget.org/packages/baxpay%2Fbaxpay_php_sdk) | 1.0.0 | BaxPay | BaxPay for PHP: take payments from your shop, refund them and receive events. |
| 2026-12-26 01:41:59 | [frontmatter/astrophp](https://www.nuget.org/packages/frontmatter%2Fastrophp) | 0.1.0-rc2 |  | Standalone Astro syntax parser for PHP, generated from the official Astro Rust… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
