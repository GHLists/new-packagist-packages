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

## Latest list — 2026-12-17 15:19 UTC

New packages created between 2026-12-17 14:19 UTC and 2026-12-17 15:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-17T15-19-25-798876Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-17 14:26:18 | [nubos/starterkit](https://www.nuget.org/packages/nubos%2Fstarterkit) | v1.97.0 |  | A Laravel starter kit for multi-tenant business applications. Start with teams,… |
| 2026-12-17 14:30:44 | [gouveatech/core](https://www.nuget.org/packages/gouveatech%2Fcore) | v0.1.0 | Angelo Gouvea | The modular application kernel of the GouveaTech PHP Framework, providing depen… |
| 2026-12-17 14:33:56 | [payc/sdk](https://www.nuget.org/packages/payc%2Fsdk) | v0.1.1 | PayC | Cliente PHP para la API de pagos PayC 3.2 |
| 2026-12-17 14:36:49 | [codevit/codev_commerce_complaint](https://www.nuget.org/packages/codevit%2Fcodev_commerce_complaint) | 1.0.0 |  | Provides an extension to Drupal Commerce for submitting, managing and notifying… |
| 2026-12-17 14:39:29 | [bensomething/craft-rocket](https://www.nuget.org/packages/bensomething%2Fcraft-rocket) | 1.0.0-beta.1 |  | Headless Craft for Astro: rebuild your front end when content changes. |
| 2026-12-17 14:43:13 | [shellrent/eppresso](https://www.nuget.org/packages/shellrent%2Feppresso) | v1.0.0 | Tobia Zanarella | A modern PHP 8.3+ EPP client library for domain registries: RFC EPP over HTTPS… |
| 2026-12-17 14:54:39 | [rodrigueskaua/laravel-route-sweep](https://www.nuget.org/packages/rodrigueskaua%2Flaravel-route-sweep) | v1.0.0 | Kauã Rodrigues | Visits every GET route of a Laravel app and reports response time, query count,… |
| 2026-12-17 14:55:15 | [sirix/mezzio-roadrunner](https://www.nuget.org/packages/sirix%2Fmezzio-roadrunner) | 0.1.0 | Sirix | RoadRunner HTTP worker layer for Mezzio: PSR-7 transport, long-running applicat… |
| 2026-12-17 15:03:56 | [mage2expert/hyva-compat-cms-category](https://www.nuget.org/packages/mage2expert%2Fhyva-compat-cms-category) | 1.0.0 | Magento Expert | Hyvä Theme compatibility module for Mage2Expert CMS Categories (mage2expert/mod… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
