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

## Latest list — 2026-12-07 22:22 UTC

New packages created between 2026-12-07 21:21 UTC and 2026-12-07 22:22 UTC.

[Full CSV](data/new-packagist-packages-2026-12-07T22-22-12-271609Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-07 21:24:18 | [tarkontech/sivarcart](https://www.nuget.org/packages/tarkontech%2Fsivarcart) | v0.1.0 | Ronald Miranda | Tienda en linea para comercios de El Salvador |
| 2026-12-07 21:28:24 | [bulko/mautic-bulko-bundle](https://www.nuget.org/packages/bulko%2Fmautic-bulko-bundle) | v1.0.0 | Bulko | Bulko SMTP relay for Mautic: adds the bulko+smtp mailer transport (smtp.bulko.i… |
| 2026-12-07 21:29:09 | [deva7mad/laravel-couriers-eg](https://www.nuget.org/packages/deva7mad%2Flaravel-couriers-eg) | v0.1.1 | Ahmad Elkenany | Couriers that deliver in Egypt behind one Laravel interface: Bosta, J&T, SideUp… |
| 2026-12-07 21:31:02 | [rapira/opentelemetry](https://www.nuget.org/packages/rapira%2Fopentelemetry) | 0.1.0 | Aleksei Gagarin | OpenTelemetry PHP SDK span exporter and header propagation getter for Rapira |
| 2026-12-07 21:31:22 | [nicodeboer/laravel-keycloak](https://www.nuget.org/packages/nicodeboer%2Flaravel-keycloak) | v0.1.0 | Nico de Boer | Complete Keycloak integration for Laravel: OIDC web login with PKCE, stateless… |
| 2026-12-07 21:36:02 | [lekoala/kaly-db](https://www.nuget.org/packages/lekoala%2Fkaly-db) | 0.1.0 |  | A small, strict PDO companion for native SQL and simple CRUD |
| 2026-12-07 21:39:27 | [mapsight/pulp-laravel](https://www.nuget.org/packages/mapsight%2Fpulp-laravel) | v1.0.0 | Paul Golmann | Runs Pulp jobs from Laravel: scheduler, queue, Artisan commands as jobs, run hi… |
| 2026-12-07 21:39:31 | [mapsight/pulp-jobs](https://www.nuget.org/packages/mapsight%2Fpulp-jobs) | v1.0.0 | Paul Golmann | Named, scheduled Pulp jobs with run history, pause/resume and console commands… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
