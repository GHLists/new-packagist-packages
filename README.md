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

## Latest list — 2026-12-15 06:19 UTC

New packages created between 2026-12-15 05:20 UTC and 2026-12-15 06:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-15T06-19-28-895133Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-15 05:27:12 | [adachsoft/job-offer-scraper-upwork](https://www.nuget.org/packages/adachsoft%2Fjob-offer-scraper-upwork) | v0.1.0 | Arkadiusz Adach | Upwork job-offer source for adachsoft/job-offer-contracts, using the official U… |
| 2026-12-15 05:39:42 | [antevemus/aspecification-redis-streams](https://www.nuget.org/packages/antevemus%2Faspecification-redis-streams) | v1.0.2 | Heliton Junior - CTO @ Anteve… | Redis Streams satellite of antevemus/aspecification: the transport and the sour… |
| 2026-12-15 06:06:55 | [hardiksolanki/laravel-component-builder](https://www.nuget.org/packages/hardiksolanki%2Flaravel-component-builder) | v1.0.0 |  | An admin panel for Laravel: Users, a Resource builder that writes models, migra… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
