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

## Latest list — 2026-12-30 05:19 UTC

New packages created between 2026-12-30 04:19 UTC and 2026-12-30 05:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-30T05-19-06-36845Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-30 04:19:52 | [kramkit/module-automatic-related-products](https://www.nuget.org/packages/kramkit%2Fmodule-automatic-related-products) | v0.7.0-beta.8 |  | Store-scoped related product rules and explainable catalog recommendations for… |
| 2026-12-30 04:20:03 | [kramkit/module-cron-queue-manager](https://www.nuget.org/packages/kramkit%2Fmodule-cron-queue-manager) | v1.1.0-rc.1 |  | Inspect cron and queue delays, trace consumer configuration and recover selecte… |
| 2026-12-30 04:20:29 | [kramkit/module-shipping-table-rates](https://www.nuget.org/packages/kramkit%2Fmodule-shipping-table-rates) | v1.0.0-rc.1 |  | Versioned Magento 2 shipping rates, destination zones, scenario testing and pro… |
| 2026-12-30 04:26:02 | [ningmeng8517-spec/gikyapi-php](https://www.nuget.org/packages/ningmeng8517-spec%2Fgikyapi-php) | v1.0.0 | Giky API | Official zero-dependency PHP 8.1+ SDK for Giky API (gikyapi.com) — 54 live AI i… |
| 2026-12-30 04:26:19 | [ningmeng8517-spec/socialmediascraper-php](https://www.nuget.org/packages/ningmeng8517-spec%2Fsocialmediascraper-php) | v1.0.0 | Social Media Scraper | Official zero-dependency PHP 8.1+ SDK for Social Media Scraper (socialmediascra… |
| 2026-12-30 04:27:44 | [kramkit/module-ajax-cart](https://www.nuget.org/packages/kramkit%2Fmodule-ajax-cart) | v1.3.0-rc.1 |  | Product previews and an editable AJAX cart for Magento listings, CMS product wi… |
| 2026-12-30 04:28:50 | [kramkit/module-smtp](https://www.nuget.org/packages/kramkit%2Fmodule-smtp) | v1.0.0-rc.1 |  | Protected Magento SMTP routes, OAuth, store-level delivery history and controll… |
| 2026-12-30 04:31:44 | [kramkit/module-product-grid](https://www.nuget.org/packages/kramkit%2Fmodule-product-grid) | v1.0.0-rc.2 |  | Preview, apply and undo reviewed edits from the Magento Admin product grid |
| 2026-12-30 04:31:46 | [kramkit/module-url-rewrite-repair](https://www.nuget.org/packages/kramkit%2Fmodule-url-rewrite-repair) | v1.1.0-rc.1 |  | Audit URL rewrites and restore missing product, category and CMS routes in revi… |
| 2026-12-30 04:45:28 | [kramkit/module-abandoned-cart-recovery](https://www.nuget.org/packages/kramkit%2Fmodule-abandoned-cart-recovery) | v1.1.0-rc.3 |  | Magento cart recovery with verified guest returns, permissioned campaigns and h… |
| 2026-12-30 04:45:28 | [kramkit/module-category-merchandising](https://www.nuget.org/packages/kramkit%2Fmodule-category-merchandising) | v1.0.0-rc.1 |  | Rank Magento categories by sales, review campaigns and audit bulk position chan… |
| 2026-12-30 04:45:28 | [kramkit/module-eu-product-safety](https://www.nuget.org/packages/kramkit%2Fmodule-eu-product-safety) | v1.3.0-rc.1 |  | Review and publish store-specific safety data, audit offers and manage product… |
| 2026-12-30 04:45:39 | [kramkit/module-eu-product-safety-feed](https://www.nuget.org/packages/kramkit%2Fmodule-eu-product-safety-feed) | v1.3.0-rc.1 |  | Direct Allegro safety updates, eBay regulatory checks and offline offer compari… |
| 2026-12-30 04:45:40 | [kramkit/module-product-alerts](https://www.nuget.org/packages/kramkit%2Fmodule-product-alerts) | v1.0.1-rc.1 |  | Back in Stock & Price Alerts for Magento with confirmed, selection-specific sub… |
| 2026-12-30 04:45:40 | [kramkit/module-product-reviews](https://www.nuget.org/packages/kramkit%2Fmodule-product-reviews) | v1.3.0-rc.1 |  | Search native Magento reviews and moderated product questions in one store-scop… |
| 2026-12-30 04:55:05 | [dynamikasolucoesweb/laravel-ocr](https://www.nuget.org/packages/dynamikasolucoesweb%2Flaravel-ocr) | v0.1.0 | Dynamika Soluções Web | Texto de PDF para sistemas Laravel: lê o que já é texto e passa o Tesseract só… |
| 2026-12-30 04:57:31 | [infrangible/m2-customer-account-navigation](https://www.nuget.org/packages/infrangible%2Fm2-customer-account-navigation) | 1.0.0 | Andreas Knollmann | Hides entries of the navigation in the customer account that a shop does not ne… |
| 2026-12-30 04:59:05 | [dynamikasolucoesweb/laravel-ia](https://www.nuget.org/packages/dynamikasolucoesweb%2Flaravel-ia) | v0.1.0 | Dynamika Soluções Web | IA para sistemas Laravel com sigilo, retirada de dados pessoais, teto de gasto… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
