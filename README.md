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

## Latest list — 2027-01-01 10:21 UTC

New packages created between 2027-01-01 09:21 UTC and 2027-01-01 10:21 UTC.

[Full CSV](data/new-packagist-packages-2027-01-01T10-21-40-363431Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2027-01-01 09:38:56 | [readwhatyouneed/server](https://www.nuget.org/packages/readwhatyouneed%2Fserver) | v0.1.1 |  | Server SDK for the Read What You Need publisher API (contract 0.18.0). |
| 2027-01-01 10:07:58 | [krrish-halder/laravel-monday](https://www.nuget.org/packages/krrish-halder%2Flaravel-monday) | v0.1.0 | Krrish Halder | A Laravel package for the monday.com API: boards, items, column values, updates… |
| 2027-01-01 10:13:06 | [infrangible/m2-catalog-product-list-block-hyva](https://www.nuget.org/packages/infrangible%2Fm2-catalog-product-list-block-hyva) | 1.0.0 | Andreas Knollmann | Shows the product lists of Infrangible modules, such as bestsellers and product… |
| 2027-01-01 10:13:07 | [infrangible/m2-catalog-product-price-discount-hyva](https://www.nuget.org/packages/infrangible%2Fm2-catalog-product-price-discount-hyva) | 1.0.0 | Andreas Knollmann | Shows the savings of Catalog Product Price Discount in stores with the Hyvä the… |
| 2027-01-01 10:13:07 | [infrangible/m2-checkout-cart-pack-upsell-hyva](https://www.nuget.org/packages/infrangible%2Fm2-checkout-cart-pack-upsell-hyva) | 1.0.0 | Andreas Knollmann | Makes Checkout Cart Pack Upsell work in stores with the Hyvä theme: the cart sh… |
| 2027-01-01 10:13:07 | [infrangible/m2-checkout-cart-popup-hyva](https://www.nuget.org/packages/infrangible%2Fm2-checkout-cart-popup-hyva) | 1.0.0 | Andreas Knollmann | Makes Checkout Cart Popup work in stores with the Hyvä theme: a popup after a p… |
| 2027-01-01 10:13:07 | [infrangible/m2-customer-group-price-preview-hyva](https://www.nuget.org/packages/infrangible%2Fm2-customer-group-price-preview-hyva) | 1.0.0 | Andreas Knollmann | Shows the price preview of Customer Group Price Preview next to the price in st… |
| 2027-01-01 10:14:15 | [unwahas/tool-commands](https://www.nuget.org/packages/unwahas%2Ftool-commands) | v1.0.0 | Brian.69 | A modern PHP library with Laravel Artisan code quality and architecture scanner… |
| 2027-01-01 10:16:48 | [infrangible/m2-bundle-option-mix-hyva](https://www.nuget.org/packages/infrangible%2Fm2-bundle-option-mix-hyva) | 1.0.0 | Andreas Knollmann | Makes Bundle Option Mix work in stores with the Hyvä theme: customers fill a bu… |
| 2027-01-01 10:17:08 | [parallelogram/craft-type](https://www.nuget.org/packages/parallelogram%2Fcraft-type) | v0.1.0 | Parallelogram | Typography filters for Craft CMS templates: shorten HTML to a number of words,… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
