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

## Latest list — 2026-12-07 03:20 UTC

New packages created between 2026-12-07 02:19 UTC and 2026-12-07 03:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-07T03-20-14-537574Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-07 02:28:55 | [libarea/blog](https://www.nuget.org/packages/libarea%2Fblog) | v0.1 | Evgeny Konchik | Blog / mini-CMS built on the HLEB2 framework: Twig themes, EditorJS editor, plu… |
| 2026-12-07 02:34:24 | [latticelog/latticelog](https://www.nuget.org/packages/latticelog%2Flatticelog) | v0.1.0-alpha.1 |  | LatticeLog SDK for PHP: structured logs to a local durable spool, shipped to la… |
| 2026-12-07 02:47:24 | [tacticmedia/aurora-dsql-dbal](https://www.nuget.org/packages/tacticmedia%2Faurora-dsql-dbal) | 1.0.1 |  | Doctrine DBAL platform and schema manager for Amazon Aurora DSQL. |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
