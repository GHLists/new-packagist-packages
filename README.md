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

## Latest list — 2026-12-25 21:21 UTC

New packages created between 2026-12-25 20:22 UTC and 2026-12-25 21:21 UTC.

[Full CSV](data/new-packagist-packages-2026-12-25T21-21-50-38381Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-25 20:28:08 | [blax-software/laravel-shop](https://www.nuget.org/packages/blax-software%2Flaravel-shop) | v1.0.0 | Blax Software | A comprehensive headless e-commerce package for Laravel |
| 2026-12-25 20:40:31 | [wedevstudios/craft-quick-seo](https://www.nuget.org/packages/wedevstudios%2Fcraft-quick-seo) | 1.0.0 | WeDevStudios | Meta tags, structured data, sitemaps, redirects, content analysis, Search Conso… |
| 2026-12-25 20:41:08 | [seebaermichi/panoro-php](https://www.nuget.org/packages/seebaermichi%2Fpanoro-php) | v0.1.0 | Michael Becker | Archives the daily Pan counters of a Laravel app and sends them to a Panoro ins… |
| 2026-12-25 20:44:53 | [yacooti/sdk](https://www.nuget.org/packages/yacooti%2Fsdk) | v0.1.0 |  | Yacooti's API for PHP: customers, invoices signed by KRA, payments and webhooks |
| 2026-12-25 20:49:42 | [armdevstack/nexus](https://www.nuget.org/packages/armdevstack%2Fnexus) | v0.1.0 |  | Impact analysis, test selection, contract checks and API contracts for Laravel… |
| 2026-12-25 21:10:48 | [uams-web/aether-clinical-apis](https://www.nuget.org/packages/uams-web%2Faether-clinical-apis) | v0.1.0 | UAMS Web Services; Josh Daugh… | A versioned, read-only clinical API registry for UAMS Statamic sites, with the… |
| 2026-12-25 21:15:22 | [77pay/openmage-payment](https://www.nuget.org/packages/77pay%2Fopenmage-payment) | 1.1.0 |  | 77 Pay hosted cryptocurrency checkout and payment reconciliation for OpenMage |
| 2026-12-25 21:19:11 | [iqson/livewire](https://www.nuget.org/packages/iqson%2Flivewire) | v0.1.0 | IQ Son | Laravel Livewire chat component for the IQ Son API: drop an AI chat with stream… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
