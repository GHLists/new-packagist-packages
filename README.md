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

## Latest list — 2026-12-21 10:22 UTC

New packages created between 2026-12-21 09:22 UTC and 2026-12-21 10:22 UTC.

[Full CSV](data/new-packagist-packages-2026-12-21T10-22-36-367575Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-21 09:33:39 | [adachsoft/draftboard](https://www.nuget.org/packages/adachsoft%2Fdraftboard) | v0.1.0 | Arkadiusz Adach | Universal graph model (nodes, edges, icons, attributes) with validation, array… |
| 2026-12-21 09:40:22 | [grommasdietz/kirby-pagepicker-status](https://www.nuget.org/packages/grommasdietz%2Fkirby-pagepicker-status) | 1.0.1 | Grommas Dietz | Adds a status option to the pagepicker field, which then offers pages of one st… |
| 2026-12-21 10:05:23 | [keboola/identifier](https://www.nuget.org/packages/keboola%2Fidentifier) | v0.2.0 |  | Immutable offline Keboola Identifier (KID 1.0-draft) parser, validator and buil… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
