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

## Latest list — 2026-12-19 18:22 UTC

New packages created between 2026-12-19 17:19 UTC and 2026-12-19 18:22 UTC.

[Full CSV](data/new-packagist-packages-2026-12-19T18-22-44-460774Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-19 17:48:36 | [tonpayclick/client](https://www.nuget.org/packages/tonpayclick%2Fclient) | v0.1.0 |  | Small service-based PHP client for TonPay invoices and signed webhooks. |
| 2026-12-19 17:55:22 | [gondas33/evita-multe-php](https://www.nuget.org/packages/gondas33%2Fevita-multe-php) | v0.1.0 | Evita Multe | PHP client for the Evita Multe API: Italian vehicle data by license plate (moto… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
