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

## Latest list — 2027-01-01 18:20 UTC

New packages created between 2027-01-01 17:20 UTC and 2027-01-01 18:20 UTC.

[Full CSV](data/new-packagist-packages-2027-01-01T18-20-54-568263Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2027-01-01 17:20:14 | [infrangible/m2-catalog-product-option-composite-hyva](https://www.nuget.org/packages/infrangible%2Fm2-catalog-product-option-composite-hyva) | 1.0.0 | Andreas Knollmann | Shows only the custom options that fit the selected variant or bundle products… |
| 2027-01-01 17:24:40 | [infrangible/m2-catalog-product-option-composite-product-hyva](https://www.nuget.org/packages/infrangible%2Fm2-catalog-product-option-composite-product-hyva) | 1.0.0 | Andreas Knollmann | Shows products as options on the page for the products of a bundle in the cart… |
| 2027-01-01 17:36:30 | [flow-php/clickhouse](https://www.nuget.org/packages/flow-php%2Fclickhouse) | 0.50.0 |  | ClickHouse client, catalog and migrations for PHP. |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
