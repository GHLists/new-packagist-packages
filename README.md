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

## Latest list — 2026-12-29 00:20 UTC

New packages created between 2026-12-28 23:20 UTC and 2026-12-29 00:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-29T00-20-42-533512Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-28 23:32:34 | [mage-os/module-netsuite-connector](https://www.nuget.org/packages/mage-os%2Fmodule-netsuite-connector) | 1.0.0 | Rocket Web Inc.; Mage-OS | NetSuite integration for Mage-OS and Magento 2 Open Source |
| 2026-12-28 23:43:30 | [qema-it/egyptian-einvoice](https://www.nuget.org/packages/qema-it%2Fegyptian-einvoice) | v1.0.0 | Sameh Sabri; QEMA IT | Laravel package for the Egyptian Tax Authority (ETA) eInvoicing & eReceipt APIs… |
| 2026-12-29 00:05:55 | [waxedphp/waxedphpdev](https://www.nuget.org/packages/waxedphp%2Fwaxedphpdev) | 0.3.23 | Waxed | Advanced views with mustache. |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
