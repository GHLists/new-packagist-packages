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

## Latest list — 2026-11-30 16:22 UTC

New packages created between 2026-11-30 15:19 UTC and 2026-11-30 16:22 UTC.

[Full CSV](data/new-packagist-packages-2026-11-30T16-22-21-467548Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-11-30 15:28:18 | [nowo-tech/dns-kit-bundle](https://www.nuget.org/packages/nowo-tech%2Fdns-kit-bundle) | v0.1.0 | Héctor Franco Aceituno; Nowo.… | DNS management for multi-tenant Symfony hosts: per-tenant provider connections… |
| 2026-11-30 16:08:11 | [infrangible/m2-catalog-product-list-sort-stock](https://www.nuget.org/packages/infrangible%2Fm2-catalog-product-list-sort-stock) | 1.0.0 | Andreas Knollmann | Moves out-of-stock products to the end of the product lists of all categories,… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
