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

## Latest list — 2026-12-04 01:30 UTC

New packages created between 2026-12-04 00:19 UTC and 2026-12-04 01:30 UTC.

[Full CSV](data/new-packagist-packages-2026-12-04T01-30-00-832586Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-04 00:43:03 | [bnussbau/trmnl-liquid-laravel](https://www.nuget.org/packages/bnussbau%2Ftrmnl-liquid-laravel) | 0.1.0 | bnussbau | TRMNL specific Liquid filters for Laravel |
| 2026-12-04 00:52:43 | [mdgascar/malagasy-address-laravel](https://www.nuget.org/packages/mdgascar%2Fmalagasy-address-laravel) | v0.1.0 |  | Laravel validation rule, Blade directive and Eloquent cast for the codes of the… |
| 2026-12-04 00:52:50 | [mdgascar/malagasy-address-symfony](https://www.nuget.org/packages/mdgascar%2Fmalagasy-address-symfony) | v0.1.0 |  | Symfony bundle: a validation constraint, a Twig filter and a Doctrine type for… |
| 2026-12-04 01:11:11 | [daworks/simple-n-easy-notification-service](https://www.nuget.org/packages/daworks%2Fsimple-n-easy-notification-service) | 1.0.0 | Deokhyoung Lee | Laravel notification channels and mail transport for NAVER Cloud Simple & Easy… |
| 2026-12-04 01:15:51 | [tinywan/webman-pgsql](https://www.nuget.org/packages/tinywan%2Fwebman-pgsql) | v1.0.0 | Tinywan | High-performance native PostgreSQL (ext-pgsql) client for Webman with automatic… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
