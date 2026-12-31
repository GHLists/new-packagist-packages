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

## Latest list — 2026-12-31 08:20 UTC

New packages created between 2026-12-31 07:20 UTC and 2026-12-31 08:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-31T08-20-20-107755Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-31 07:26:42 | [jc-it/jortt-api-php](https://www.nuget.org/packages/jc-it%2Fjortt-api-php) | v2.0.0 | Joey Claessen | PHP client for the Jortt bookkeeping and invoicing API (v5) |
| 2026-12-31 07:55:26 | [loki/magento2-admin-sales](https://www.nuget.org/packages/loki%2Fmagento2-admin-sales) | 0.1.0 |  | Sales grids (orders, invoices, shipments, credit memos) in the Magento Admin Pa… |
| 2026-12-31 08:00:22 | [urgesta/craft-data-mask](https://www.nuget.org/packages/urgesta%2Fcraft-data-mask) | 1.0.0 | Urgesta AS | One console command that replaces user names, emails, addresses and the text fi… |
| 2026-12-31 08:00:22 | [urgesta/craft-publish-later](https://www.nuget.org/packages/urgesta%2Fcraft-publish-later) | 1.0.0 | Urgesta AS | Schedule a draft of a live entry to be applied at a date and time you choose. C… |
| 2026-12-31 08:00:22 | [urgesta/craft-recently-opened](https://www.nuget.org/packages/urgesta%2Fcraft-recently-opened) | 1.0.0 | Urgesta AS | A dashboard widget and menu page that bring each person back to the entries, as… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
