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

## Latest list — 2026-12-05 01:20 UTC

New packages created between 2026-12-05 00:22 UTC and 2026-12-05 01:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-05T01-20-38-565399Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-05 00:24:09 | [it-pack/tools-phpstan](https://www.nuget.org/packages/it-pack%2Ftools-phpstan) | 1.0.0 |  | Shared PHPStan rules for the it-pack ecosystem |
| 2026-12-05 00:37:31 | [presentkim/big-number](https://www.nuget.org/packages/presentkim%2Fbig-number) | 0.1.0 |  | Immutable mantissa/exponent number for incremental games: values far beyond the… |
| 2026-12-05 00:39:00 | [presentkim/libdb](https://www.nuget.org/packages/presentkim%2Flibdb) | 0.1.0 |  | Async SQL library for axolotl-pm/PocketMine-MP: typed table objects, a query DS… |
| 2026-12-05 00:50:40 | [adruvo/einvoice-sk](https://www.nuget.org/packages/adruvo%2Feinvoice-sk) | v0.3.0 |  | Slovak e-invoices (eFaktúra 2027) in PHP: create, validate and import Peppol BI… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
