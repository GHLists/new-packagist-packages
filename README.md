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

## Latest list — 2026-11-29 11:19 UTC

New packages created between 2026-11-29 10:18 UTC and 2026-11-29 11:19 UTC.

[Full CSV](data/new-packagist-packages-2026-11-29T11-19-12-819944Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-11-29 10:44:43 | [alareqi/filament-ai-assistant](https://www.nuget.org/packages/alareqi%2Ffilament-ai-assistant) | 1.0.0 |  | A panel assistant that prepares reviewable changes through existing Filament re… |
| 2026-11-29 10:51:37 | [review-automation/magento2-reviews](https://www.nuget.org/packages/review-automation%2Fmagento2-reviews) | 0.1.0-beta.1 | William James Wright; Review… | Configurable Magento 2 review requests, customer feedback, product review email… |
| 2026-11-29 10:59:28 | [sec/cmselements](https://www.nuget.org/packages/sec%2Fcmselements) | 1.0.3 | Stefan Eik Christiansen | Additional CMS blocks and elements. |
| 2026-11-29 11:06:20 | [airsoft-defense/connector](https://www.nuget.org/packages/airsoft-defense%2Fconnector) | v0.1.0 | Airsoft Defence Ltd. | PHP SDK for the Airsoft Defence API |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
