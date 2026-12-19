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

## Latest list — 2026-12-19 14:19 UTC

New packages created between 2026-12-19 13:22 UTC and 2026-12-19 14:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-19T14-19-13-783713Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-19 13:28:12 | [nimcoronet/php-sdk](https://www.nuget.org/packages/nimcoronet%2Fphp-sdk) | v0.1.0 | Coronet contributors | PHP client SDK for Coronet and PocketBase (records, auth, anonymous auth, realt… |
| 2026-12-19 13:45:34 | [survos/agent-console-bundle](https://www.nuget.org/packages/survos%2Fagent-console-bundle) | 2.47.34 |  | A persistent local review console with A2UI forms and per-session decision hist… |
| 2026-12-19 14:15:19 | [laulamanapps/receipt-printer-cloudprnt](https://www.nuget.org/packages/laulamanapps%2Freceipt-printer-cloudprnt) | v1.0.0 | Laurens Laman | Star CloudPRNT server implementation for the laulamanapps/receipt-printer libra… |
| 2026-12-19 14:15:19 | [laulamanapps/receipt-printer-driver-star-micronics](https://www.nuget.org/packages/laulamanapps%2Freceipt-printer-driver-star-micronics) | v1.0.0 | Laurens Laman | A library containing printer drivers for Star Micronics printers |
| 2026-12-19 14:15:20 | [laulamanapps/receipt-printer](https://www.nuget.org/packages/laulamanapps%2Freceipt-printer) | v1.0.0 | Laurens Laman | A library to print receipts |
| 2026-12-19 14:15:20 | [laulamanapps/receipt-printer-star-document-markup](https://www.nuget.org/packages/laulamanapps%2Freceipt-printer-star-document-markup) | v1.0.0 | Laurens Laman | A library to print receipts using Star Document Markup |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
