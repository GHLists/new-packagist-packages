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

## Latest list — 2026-11-29 19:21 UTC

New packages created between 2026-11-29 18:20 UTC and 2026-11-29 19:21 UTC.

[Full CSV](data/new-packagist-packages-2026-11-29T19-21-09-303607Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-11-29 18:25:00 | [whilesmart/entitlements-revenuecat](https://www.nuget.org/packages/whilesmart%2Fentitlements-revenuecat) | 0.1.0 | Whilesmart Team | RevenueCat adapter for whilesmart/eloquent-entitlements: app store and Play pur… |
| 2026-11-29 18:28:33 | [valerianmemsk/laravel-semantic-search](https://www.nuget.org/packages/valerianmemsk%2Flaravel-semantic-search) | v1.0.0 | Valerian Memsk | Semantic & hybrid search with native vector embeddings for Laravel on MariaDB a… |
| 2026-11-29 18:28:54 | [metricool/mautic-housekeeping-bundle](https://www.nuget.org/packages/metricool%2Fmautic-housekeeping-bundle) | v1.0.0 | Metricool; Leuchtfeuer Digita… | Deletes old rows from Mautic's largest tables, so the database stays small |
| 2026-11-29 18:30:05 | [abdur-rahaman/laravel-bd-payment](https://www.nuget.org/packages/abdur-rahaman%2Flaravel-bd-payment) | v1.0.1 | Abdurrahaman | Universal Laravel Payment Gateway Package for Bangladesh - bKash, Nagad, SSLCom… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
