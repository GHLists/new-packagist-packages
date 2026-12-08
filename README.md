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

## Latest list — 2026-12-08 05:20 UTC

New packages created between 2026-12-08 04:20 UTC and 2026-12-08 05:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-08T05-20-47-526447Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-08 04:30:18 | [aisaas/connector-laravel](https://www.nuget.org/packages/aisaas%2Fconnector-laravel) | v1.0.0 |  | Connects a Laravel backend to the AI SaaS assistant: discovers your API routes… |
| 2026-12-08 04:33:28 | [cmstechnosolutions/laravel-sms-gateway](https://www.nuget.org/packages/cmstechnosolutions%2Flaravel-sms-gateway) | v0.1.1 | CMS Techno Solutions | Send SMS from a Laravel app through the CMS Techno Solutions SMS gateway: signe… |
| 2026-12-08 04:39:39 | [adachsoft/job-offer-storage-json](https://www.nuget.org/packages/adachsoft%2Fjob-offer-storage-json) | v0.1.0 |  | JSON file storage implementation for job offer contracts. |
| 2026-12-08 04:48:58 | [prashantdhungana/fhir-php](https://www.nuget.org/packages/prashantdhungana%2Ffhir-php) | v0.1.0 | Prashant Sharma Dhungana | A small, framework-agnostic FHIR R4 client and toolkit for PHP: OAuth2 client c… |
| 2026-12-08 04:53:05 | [larasopp/larasopp](https://www.nuget.org/packages/larasopp%2Flarasopp) | v2.0.0 | Sergey Serov; Oleg Abramov | Websocket events for laravel |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
