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

## Latest list — 2026-12-30 16:20 UTC

New packages created between 2026-12-30 15:23 UTC and 2026-12-30 16:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-30T16-20-44-149782Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-30 15:25:11 | [loki/magento2-admin-customer](https://www.nuget.org/packages/loki%2Fmagento2-admin-customer) | 0.1.0 |  | Customers grid and form in the Magento Admin Panel built with Loki Admin Compon… |
| 2026-12-30 15:28:34 | [amptech/laravel-solid-structure](https://www.nuget.org/packages/amptech%2Flaravel-solid-structure) | v1.1.1 | Oscar Amperez | Generador de arquitectura SOLID para Laravel (Repository Pattern, Services, DTO… |
| 2026-12-30 15:44:36 | [silin/impact-graph-engine](https://www.nuget.org/packages/silin%2Fimpact-graph-engine) | v0.1.0 |  | The common part of silin/magento-impact-graph and silin/shopware-impact-graph.… |
| 2026-12-30 15:46:14 | [keasy9/laravel-modules](https://www.nuget.org/packages/keasy9%2Flaravel-modules) | 0.1.0 | keasy9 | Modular structure for Laravel applications: automatic module discovery, convent… |
| 2026-12-30 16:10:49 | [adt/api-logger](https://www.nuget.org/packages/adt%2Fapi-logger) | v1.0.0 | Apps Dev Team | Logs calls to third-party APIs (request, response, status, duration, connection… |
| 2026-12-30 16:18:02 | [jauhar/jtech](https://www.nuget.org/packages/jauhar%2Fjtech) | v1.0.0 | jauharimtikhan |  |
| 2026-12-30 16:20:39 | [raulfraile/ladybug-laravel](https://www.nuget.org/packages/raulfraile%2Fladybug-laravel) | v0.1.0 | Raul Fraile | Laravel package for Ladybug, a simple PHP variable dumper |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
