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

## Latest list — 2026-12-31 22:20 UTC

New packages created between 2026-12-31 21:21 UTC and 2026-12-31 22:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-31T22-20-59-10904Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-31 21:21:54 | [infrangible/m2-catalog-product-attribute-relation](https://www.nuget.org/packages/infrangible%2Fm2-catalog-product-attribute-relation) | 1.0.0 | Andreas Knollmann | Shows matching products on the product page by rules with attributes, for examp… |
| 2026-12-31 21:22:26 | [infrangible/m2-catalog-assignment](https://www.nuget.org/packages/infrangible%2Fm2-catalog-assignment) | 1.0.0 | Andreas Knollmann | Assigns products to categories automatically by rules with product attributes,… |
| 2026-12-31 21:30:31 | [infrangible/m2-catalog-attribute-generator](https://www.nuget.org/packages/infrangible%2Fm2-catalog-attribute-generator) | 1.0.0 | Andreas Knollmann | Fills text attributes of products from templates with other attributes, for exa… |
| 2026-12-31 21:32:26 | [infrangible/m2-newsletter-checkout](https://www.nuget.org/packages/infrangible%2Fm2-newsletter-checkout) | 1.0.0 | Andreas Knollmann | Lets customers subscribe to the newsletter with a checkbox in the checkout and… |
| 2026-12-31 21:37:53 | [infrangible/m2-eav-attribute-option-image](https://www.nuget.org/packages/infrangible%2Fm2-eav-attribute-option-image) | 1.0.0 | Andreas Knollmann | Shows images for the options of product attributes, for example logos of brands… |
| 2026-12-31 21:40:55 | [infrangible/m2-catalog-product-name](https://www.nuget.org/packages/infrangible%2Fm2-catalog-product-name) | 1.0.0 | Andreas Knollmann | Shows the brand or other attributes before and after the name of products, in l… |
| 2026-12-31 21:45:13 | [infrangible/m2-shop-transfer](https://www.nuget.org/packages/infrangible%2Fm2-shop-transfer) | 1.0.0 | Andreas Knollmann | Transfers CMS pages, CMS blocks, widgets, email and newsletter templates to ano… |
| 2026-12-31 21:45:14 | [kiltau/module-ui](https://www.nuget.org/packages/kiltau%2Fmodule-ui) | v1.0.0 | Dmitrij Kiltau | Fusion components, styles and scripts shared by Neos backend modules |
| 2026-12-31 21:45:49 | [infrangible/m2-cms-storage-download](https://www.nuget.org/packages/infrangible%2Fm2-cms-storage-download) | 1.0.0 | Andreas Knollmann | Widget that offers the files of a media gallery folder for download, one by one… |
| 2026-12-31 21:50:27 | [infrangible/m2-customer-events](https://www.nuget.org/packages/infrangible%2Fm2-customer-events) | 1.0.0 | Andreas Knollmann | Dispatches one event per request when a customer was created, changed or delete… |
| 2026-12-31 21:52:03 | [blackwall/blackwall-laravel](https://www.nuget.org/packages/blackwall%2Fblackwall-laravel) | v0.1.0 | Kyle Milloy | Detects, blocks and records AI-driven attackers such as ARTEX in Laravel applic… |
| 2026-12-31 21:53:43 | [infrangible/m2-sales-rule-discount-rounding](https://www.nuget.org/packages/infrangible%2Fm2-sales-rule-discount-rounding) | 1.0.0 | Andreas Knollmann | Rounds the discounts of cart price rules so that every single piece has the sam… |
| 2026-12-31 21:54:51 | [infrangible/m2-store-host-alias](https://www.nuget.org/packages/infrangible%2Fm2-store-host-alias) | 1.0.0 | Andreas Knollmann | Serves a store under further host names without redirecting to its base URL. |
| 2026-12-31 21:57:16 | [infrangible/m2-sales-return](https://www.nuget.org/packages/infrangible%2Fm2-sales-return) | 1.0.0 | Andreas Knollmann | Lets customers and guests request the return of shipped items themselves and li… |
| 2026-12-31 22:01:04 | [infrangible/m2-order-pickup-reminder](https://www.nuget.org/packages/infrangible%2Fm2-order-pickup-reminder) | 1.0.0 | Andreas Knollmann | Reminds customers of orders that wait for pickup in a store and reports the one… |
| 2026-12-31 22:08:29 | [blackwall/blackwall](https://www.nuget.org/packages/blackwall%2Fblackwall) | v0.1.0 | Kyle Milloy | Detects and blocks AI-driven attackers such as ARTEX in any PHP application |
| 2026-12-31 22:09:57 | [infrangible/m2-order-review-reminder](https://www.nuget.org/packages/infrangible%2Fm2-order-review-reminder) | 1.0.0 | Andreas Knollmann | Asks customers by mail for reviews of their ordered products, some days after t… |
| 2026-12-31 22:11:06 | [infrangible/m2-checkout-cart-popup](https://www.nuget.org/packages/infrangible%2Fm2-checkout-cart-popup) | 1.0.0 | Andreas Knollmann | Shows a popup after a product was added to the cart, with the ways to the cart… |
| 2026-12-31 22:14:22 | [infrangible/m2-checkout-cart-pack-upsell](https://www.nuget.org/packages/infrangible%2Fm2-checkout-cart-pack-upsell) | 1.0.0 | Andreas Knollmann | Shows in the cart how many pieces are missing to complete a pack, with a link t… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
