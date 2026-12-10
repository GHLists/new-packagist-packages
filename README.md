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

## Latest list — 2026-12-10 15:22 UTC

New packages created between 2026-12-10 14:20 UTC and 2026-12-10 15:22 UTC.

[Full CSV](data/new-packagist-packages-2026-12-10T15-22-21-298245Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-10 14:20:53 | [skyhacker/laravel-payments](https://www.nuget.org/packages/skyhacker%2Flaravel-payments) | v0.1.0-beta.1 |  | A driver-based payment processing package for Laravel. |
| 2026-12-10 14:23:06 | [jvmtech/node-migration-loader](https://www.nuget.org/packages/jvmtech%2Fnode-migration-loader) | 1.0.1 | Michel Löw | PHP loader for node-migrations |
| 2026-12-10 14:33:20 | [solvebeam/twinfield-fixtures](https://www.nuget.org/packages/solvebeam%2Ftwinfield-fixtures) | v1.0.0 | Remco Tolsma | Anonymized responses of the Twinfield SOAP and REST APIs, for the tests of the… |
| 2026-12-10 14:51:07 | [dg-fuadmhnr/cms-analytics](https://www.nuget.org/packages/dg-fuadmhnr%2Fcms-analytics) | v1.0.0 | dg-fuadmhnr | Google Analytics (GA4) dashboard page for Filament 4/5 with date-range filterin… |
| 2026-12-10 14:58:03 | [brainshahriar/laravel-llm-gateway](https://www.nuget.org/packages/brainshahriar%2Flaravel-llm-gateway) | v1.0.0 |  | A reliable, testable LLM gateway for Laravel - prompt versioning, structured ou… |
| 2026-12-10 15:12:11 | [ostrel-php/ostrel](https://www.nuget.org/packages/ostrel-php%2Fostrel) | v0.1.0 | XuruDragon | Lightweight and explicit API framework built on Symfony |
| 2026-12-10 15:15:17 | [adachsoft/secrets-keeper-contracts](https://www.nuget.org/packages/adachsoft%2Fsecrets-keeper-contracts) | v0.1.0 | Arkadiusz Adach | Framework-independent contracts and value types for secure secret-management in… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
