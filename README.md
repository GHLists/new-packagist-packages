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

## Latest list — 2026-12-25 09:18 UTC

New packages created between 2026-12-25 08:19 UTC and 2026-12-25 09:18 UTC.

[Full CSV](data/new-packagist-packages-2026-12-25T09-18-59-219061Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-25 08:36:50 | [cbfoundry/laravel-monitoring](https://www.nuget.org/packages/cbfoundry%2Flaravel-monitoring) | v0.1.1 |  | Error reports without personal data, and scheduler and queue heartbeats, for La… |
| 2026-12-25 08:51:33 | [vanchisto/php-testing](https://www.nuget.org/packages/vanchisto%2Fphp-testing) | 1.0.0 | Ivan Chistyakov | Vanchisto PHP Testing |
| 2026-12-25 09:09:15 | [skrynya/laravel-database-search](https://www.nuget.org/packages/skrynya%2Flaravel-database-search) | 2026.12.1 | Serhii Nekhaienko | Attribute-driven PostgreSQL database search and trigram indexes for Laravel Sco… |
| 2026-12-25 09:16:21 | [kramkit/module-catalog-permissions](https://www.nuget.org/packages/kramkit%2Fmodule-catalog-permissions) | v2.0.3 |  | Company, role, customer and group catalog access, price visibility and purchase… |
| 2026-12-25 09:16:21 | [kramkit/module-webhooks](https://www.nuget.org/packages/kramkit%2Fmodule-webhooks) | v2.4.0 |  | Signed Magento webhooks with synchronous cart and order validation, a transacti… |
| 2026-12-25 09:16:22 | [kramkit/module-product-feed](https://www.nuget.org/packages/kramkit%2Fmodule-product-feed) | v2.6.0 |  | Store-scoped product feeds, catalog audits, publication safeguards and optional… |
| 2026-12-25 09:16:22 | [kramkit/module-product-import](https://www.nuget.org/packages/kramkit%2Fmodule-product-import) | v4.0.0 |  | Magento supplier catalog imports, guarded price and multi-source inventory upda… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
