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

## Latest list — 2026-12-29 05:22 UTC

New packages created between 2026-12-29 04:22 UTC and 2026-12-29 05:22 UTC.

[Full CSV](data/new-packagist-packages-2026-12-29T05-22-04-068715Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-29 04:31:03 | [laveroadmin/analytics](https://www.nuget.org/packages/laveroadmin%2Fanalytics) | v1.0.0 | Aleksandr Kireev | Full-featured Yandex Metrika and Google Analytics 4 (GA4/GTM) suite for LaveroA… |
| 2026-12-29 04:48:45 | [magepow/onestepcheckout](https://www.nuget.org/packages/magepow%2Fonestepcheckout) | 2.0.0 | Magepow | Magepow One Step Checkout for Magento 2 |
| 2026-12-29 04:50:27 | [mh185/multichain-memo-address-validator](https://www.nuget.org/packages/mh185%2Fmultichain-memo-address-validator) | v1.0.0 |  | Deterministic pre-flight address format and mandatory destination tag/memo vali… |
| 2026-12-29 05:07:26 | [mathsgod/puxt-config](https://www.nuget.org/packages/mathsgod%2Fpuxt-config) | 1.0.0 |  | Nested configuration and recursive merging for PUXT |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
