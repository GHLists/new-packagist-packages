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

## Latest list — 2026-12-17 22:22 UTC

New packages created between 2026-12-17 21:20 UTC and 2026-12-17 22:22 UTC.

[Full CSV](data/new-packagist-packages-2026-12-17T22-22-33-726694Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-17 21:22:20 | [wappalyzer/sdk](https://www.nuget.org/packages/wappalyzer%2Fsdk) | v1.0.0 |  | Official Wappalyzer API v3 client for PHP |
| 2026-12-17 21:45:46 | [udibo/oauth2](https://www.nuget.org/packages/udibo%2Foauth2) | v0.1.0 |  | OAuth 2.0 and OpenID Connect for PHP |
| 2026-12-17 21:48:13 | [wispr/scheduler](https://www.nuget.org/packages/wispr%2Fscheduler) | v0.2.0-alpha |  | Cron expressions, a schedule you can read, and one entry in the system crontab. |
| 2026-12-17 21:48:17 | [wispr/affiliate](https://www.nuget.org/packages/wispr%2Faffiliate) | v0.2.0-alpha |  | Rewrite outbound shop links with your affiliate identifiers, at render time, fr… |
| 2026-12-17 21:48:37 | [guillaumetissier/reed-solomon](https://www.nuget.org/packages/guillaumetissier%2Freed-solomon) | v1.0.0 | Guillaume Tissier | A PHP library for Reed-Solomon error correction codes over binary Galois fields… |
| 2026-12-17 21:51:35 | [stacklab/payloadfox](https://www.nuget.org/packages/stacklab%2Fpayloadfox) | v0.1.1 | Stacklab | PayloadFox PHP SDK - publish events and read them back with bounded retries. |
| 2026-12-17 21:59:38 | [adachsoft/job-offer-radar-sdk](https://www.nuget.org/packages/adachsoft%2Fjob-offer-radar-sdk) | v0.1.0 | Arkadiusz Adach | Typed PHP SDK (PSR-18) for the Job Offer Radar API, generated from its OpenAPI… |
| 2026-12-17 22:16:59 | [rat.md/laravel-easybill-sdk](https://www.nuget.org/packages/rat.md%2Flaravel-easybill-sdk) | 0.1.0 | Sam | An EasyBill SDK for integrating with EasyBills services, using a Laravel-alike… |
| 2026-12-17 22:18:12 | [harakasend/harakasend-php](https://www.nuget.org/packages/harakasend%2Fharakasend-php) | v0.1.0 |  | PHP client for the Haraka Send email API |
| 2026-12-17 22:21:06 | [nubos/starterkit](https://www.nuget.org/packages/nubos%2Fstarterkit) | v1.99.0 |  | A Laravel starter kit for multi-tenant business applications. Start with teams,… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
