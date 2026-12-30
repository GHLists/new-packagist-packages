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

## Latest list — 2026-12-30 00:20 UTC

New packages created between 2026-12-29 23:19 UTC and 2026-12-30 00:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-30T00-20-38-58252Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-29 23:23:05 | [paeire/laravel-deploy-watch](https://www.nuget.org/packages/paeire%2Flaravel-deploy-watch) | v0.1.0 | Sergio Avalos | Know which version every Laravel queue worker is really running after a deploy. |
| 2026-12-29 23:24:32 | [infrangible/m2-order-payment-reminder](https://www.nuget.org/packages/infrangible%2Fm2-order-payment-reminder) | 1.0.0 | Andreas Knollmann | Reminds customers of unpaid orders by mail in up to four steps, from a friendly… |
| 2026-12-29 23:25:57 | [larapix/larapix](https://www.nuget.org/packages/larapix%2Flarapix) | v1.0.0 |  | Laravel-inspired. API-optimized. Lightweight modular API-first backend applicat… |
| 2026-12-29 23:30:24 | [pinkcrab/perique-build](https://www.nuget.org/packages/pinkcrab%2Fperique-build) | 1.0.1 | Glynn Quelch | Builds, checks and tests a WordPress plugin with its own copy of its Composer p… |
| 2026-12-29 23:38:17 | [diepxuan/laravel-catalog](https://www.nuget.org/packages/diepxuan%2Flaravel-catalog) | 4.3.4 | Tran Ngoc Duc | Catalog package for DXPanel |
| 2026-12-29 23:58:14 | [smarfle/concrete-booking](https://www.nuget.org/packages/smarfle%2Fconcrete-booking) | v0.9.0 | Smarfle | Adds your Smarfle online booking form and a Book now button to a Concrete CMS s… |
| 2026-12-30 00:12:42 | [citomni/testing](https://www.nuget.org/packages/citomni%2Ftesting) | v1.0.0.0 | Lars Grove Mortensen | Shared development-only testing toolkit for CitOmni. Pragmatic, reusable tools… |
| 2026-12-30 00:14:56 | [xylis/senscritique-client](https://www.nuget.org/packages/xylis%2Fsenscritique-client) | v0.1.0 |  | Unofficial PHP SDK for the SensCritique GraphQL API |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
