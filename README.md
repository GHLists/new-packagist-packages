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

## Latest list — 2026-12-13 05:21 UTC

New packages created between 2026-12-13 04:18 UTC and 2026-12-13 05:21 UTC.

[Full CSV](data/new-packagist-packages-2026-12-13T05-21-46-135594Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-13 04:36:20 | [cpt-treeds/seat-ratting-tracker](https://www.nuget.org/packages/cpt-treeds%2Fseat-ratting-tracker) | 0.3.0 |  | SeAT 5 ratting bounty and NPC kill statistics |
| 2026-12-13 04:53:24 | [finatic/server-sdk](https://www.nuget.org/packages/finatic%2Fserver-sdk) | v0.1.0 | Finatic | Finatic server SDK for PHP: sessions, Connect portal URLs, account data, orders… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
