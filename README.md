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

## Latest list — 2026-12-09 16:20 UTC

New packages created between 2026-12-09 15:21 UTC and 2026-12-09 16:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-09T16-20-10-230061Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-09 15:48:10 | [evopdf/next-client](https://www.nuget.org/packages/evopdf%2Fnext-client) | 15.1.0 | EVO PDF Software | EvoPdf Next client for PHP: convert HTML, Word, Excel, RTF and Markdown to PDF… |
| 2026-12-09 15:53:46 | [yu-dev/module-liqpay-rro](https://www.nuget.org/packages/yu-dev%2Fmodule-liqpay-rro) | v1.0.0 | Yuriy Akishin | Fiscal receipts (PRRO) for LiqPay payments in Magento 2: the order items go to… |
| 2026-12-09 15:59:15 | [solvebeam/wp-router](https://www.nuget.org/packages/solvebeam%2Fwp-router) | v1.0.0 | SolveBeam; Remco Tolsma | Lightweight router for custom URLs in WordPress plugins, built on rewrite rules… |
| 2026-12-09 16:02:06 | [winnovative/next-client](https://www.nuget.org/packages/winnovative%2Fnext-client) | 21.1.0 | Winnovative Software | Winnovative PDF Next client for PHP: convert HTML, Word, Excel, RTF and Markdow… |
| 2026-12-09 16:03:34 | [doppar/faultline](https://www.nuget.org/packages/doppar%2Ffaultline) | v4.0 | Mahedi Hasan | Error handling, interactive error pages and console exception output for the Do… |
| 2026-12-09 16:10:41 | [adammpkins/commonmark-typst](https://www.nuget.org/packages/adammpkins%2Fcommonmark-typst) | v0.1.0 | Adam Perkins | A league/commonmark renderer that turns Markdown into Typst markup |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
