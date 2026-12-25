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

## Latest list — 2026-12-25 12:23 UTC

New packages created between 2026-12-25 11:21 UTC and 2026-12-25 12:23 UTC.

[Full CSV](data/new-packagist-packages-2026-12-25T12-23-25-154303Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-25 11:26:15 | [creasitenet/metricoa-laravel](https://www.nuget.org/packages/creasitenet%2Fmetricoa-laravel) | v0.1.0 | Edouard Boissel | Laravel SDK for Metricoa — track product events with a small, non-blocking clie… |
| 2026-12-25 12:12:28 | [bfsgradar/shopware-widerrufsprotokoll](https://www.nuget.org/packages/bfsgradar%2Fshopware-widerrufsprotokoll) | v1.1.0 | BFSG-Radar | Shopware 6: speichert jeden Widerruf aus dem eingebauten Formular (§ 356a BGB)… |
| 2026-12-25 12:16:59 | [elgibor-solution/laravel-loki-logging](https://www.nuget.org/packages/elgibor-solution%2Flaravel-loki-logging) | 2.0.0 | Sven Mol; Rafael de Morais; J… | Logging to Loki for Laravel |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
