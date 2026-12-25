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

## Latest list — 2026-12-25 02:22 UTC

New packages created between 2026-12-25 01:21 UTC and 2026-12-25 02:22 UTC.

[Full CSV](data/new-packagist-packages-2026-12-25T02-22-37-810845Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-25 01:32:21 | [webcoast/cross-site-hreflang](https://www.nuget.org/packages/webcoast%2Fcross-site-hreflang) | v1.0.0 | Thorben Nissen | hreflang links between pages of different TYPO3 sites, e.g. one site per langua… |
| 2026-12-25 01:46:44 | [sunrice/tickets](https://www.nuget.org/packages/sunrice%2Ftickets) | v0.1.0 |  | Support tickets for apps on Sunrice SaaS: customers ask in their panel, staff a… |
| 2026-12-25 01:48:15 | [embark-systems/qrencode](https://www.nuget.org/packages/embark-systems%2Fqrencode) | v1.0.0 |  | PHP extension for generating QR codes as PNG and SVG images using libqrencode |
| 2026-12-25 02:06:20 | [gek/collections](https://www.nuget.org/packages/gek%2Fcollections) | v1.0.0 | Atakan Çalışkan | Lightweight, performance-focused PHP collections library with a lazy LINQ-like… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
