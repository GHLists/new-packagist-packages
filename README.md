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

## Latest list — 2027-01-01 14:19 UTC

New packages created between 2027-01-01 13:22 UTC and 2027-01-01 14:19 UTC.

[Full CSV](data/new-packagist-packages-2027-01-01T14-19-41-566605Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2027-01-01 13:30:59 | [infrangible/m2-catalog-product-qty-hyva](https://www.nuget.org/packages/infrangible%2Fm2-catalog-product-qty-hyva) | 1.0.0 | Andreas Knollmann | Shows the price on the product page as the total for the entered quantity in st… |
| 2027-01-01 13:42:01 | [infrangible/m2-catalog-product-qty-steps-hyva](https://www.nuget.org/packages/infrangible%2Fm2-catalog-product-qty-steps-hyva) | 1.0.0 | Andreas Knollmann | Replaces the quantity field with a drop-down of fixed quantities on the product… |
| 2027-01-01 13:47:06 | [adachsoft/project-validator-gitignore](https://www.nuget.org/packages/adachsoft%2Fproject-validator-gitignore) | v0.1.0 | AdachSoft | Project validator for required .gitignore entries |
| 2027-01-01 13:56:48 | [infrangible/m2-catalog-product-unit-price-hyva](https://www.nuget.org/packages/infrangible%2Fm2-catalog-product-unit-price-hyva) | 1.0.0 | Andreas Knollmann | Shows the unit price and contents of products in stores with the Hyvä theme, on… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
