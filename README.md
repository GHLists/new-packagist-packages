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

## Latest list — 2026-12-23 21:20 UTC

New packages created between 2026-12-23 20:19 UTC and 2026-12-23 21:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-23T21-20-52-124772Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-23 20:24:01 | [putrafajarh/short-uuid](https://www.nuget.org/packages/putrafajarh%2Fshort-uuid) | v1.0.0 | Putra Fajar H | Shorten standard UUIDs (v7, v4, ...) into compact strings and restore them loss… |
| 2026-12-23 20:36:38 | [padmission/data-lens](https://www.nuget.org/packages/padmission%2Fdata-lens) | v4.0.0 | Padmission | Provides a Custom Report Resource for your Filament application that allows use… |
| 2026-12-23 20:36:51 | [thefrosty/wp-resend](https://www.nuget.org/packages/thefrosty%2Fwp-resend) | 1.0.0 | Austin Passy | Send all WordPress email through Resend, using the official Resend PHP SDK. |
| 2026-12-23 20:42:36 | [magetips/module-odoo](https://www.nuget.org/packages/magetips%2Fmodule-odoo) | 0.1.0 | Muhammad Umar | Queue-based Magento 2 connector for Odoo 17 to 20: orders, customers, payments,… |
| 2026-12-23 21:08:28 | [stijnhau/inactive-account-bundle](https://www.nuget.org/packages/stijnhau%2Finactive-account-bundle) | v0.1.0 |  | Inactive accounts for Symfony apps: remembers when users were last active, warn… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
