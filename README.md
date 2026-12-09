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

## Latest list — 2026-12-09 14:23 UTC

New packages created between 2026-12-09 13:20 UTC and 2026-12-09 14:23 UTC.

[Full CSV](data/new-packagist-packages-2026-12-09T14-23-15-50912Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-09 13:29:09 | [infrangible/m2-import-catalog-product](https://www.nuget.org/packages/infrangible%2Fm2-import-catalog-product) | 1.0.0 | Andreas Knollmann | Technical groundwork for imports of products: creates and updates products with… |
| 2026-12-09 13:53:25 | [chatlab/module-chatbot](https://www.nuget.org/packages/chatlab%2Fmodule-chatbot) | 1.0.0 |  | ChatLab AI chatbot for Magento 2 and Adobe Commerce: adds the ChatLab chat widg… |
| 2026-12-09 13:53:50 | [hestec/silverstripe-travelsearch](https://www.nuget.org/packages/hestec%2Fsilverstripe-travelsearch) | 1.0.0 | Eric Hes | Travelsearch |
| 2026-12-09 13:55:40 | [survos/cicerone-bundle](https://www.nuget.org/packages/survos%2Fcicerone-bundle) | 2.47.14 |  | Multilingual audio guides: translate a tour stop or catalog record through ling… |
| 2026-12-09 13:55:42 | [fluffydiscord/markdown-processing](https://www.nuget.org/packages/fluffydiscord%2Fmarkdown-processing) | v0.1.0 | Rostislav Kaleta | Symfony bundle that turns web pages, emails and documents into clean markdown a… |
| 2026-12-09 13:57:54 | [pgveil/laravel](https://www.nuget.org/packages/pgveil%2Flaravel) | v1.0.0 |  | Official Laravel package for pgveil EU Vault tokenization (Eloquent Cast), Stri… |
| 2026-12-09 14:14:36 | [turbo/php-sensitive-word](https://www.nuget.org/packages/turbo%2Fphp-sensitive-word) | v1.0.0 |  | Standalone UTF-8 sensitive word filter |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
