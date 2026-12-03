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

## Latest list — 2026-12-03 05:21 UTC

New packages created between 2026-12-03 04:20 UTC and 2026-12-03 05:21 UTC.

[Full CSV](data/new-packagist-packages-2026-12-03T05-21-09-180026Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-03 04:21:05 | [mu7ic/laravel-russian-requisites](https://www.nuget.org/packages/mu7ic%2Flaravel-russian-requisites) | v1.0.0 | Mu7ic | Laravel validation rules for Russian requisites: INN, OGRN, OGRNIP, KPP, SNILS,… |
| 2026-12-03 04:36:13 | [sudippalash/sms-gateway](https://www.nuget.org/packages/sudippalash%2Fsms-gateway) | 1.0.0 |  | Send SMS through Bangladeshi gateways (BulkSMSBD, SSL Wireless, Alpha SMS) from… |
| 2026-12-03 04:36:37 | [kodevia/laravel-deeplink](https://www.nuget.org/packages/kodevia%2Flaravel-deeplink) | v1.0.0 |  | Reusable Laravel package for short deep links, Android App Links (assetlinks.js… |
| 2026-12-03 04:52:30 | [klsoft/yii3-cms](https://www.nuget.org/packages/klsoft%2Fyii3-cms) | 1.0.0 |  | A content management system based on the Yii3 framework that uses the Doctrine… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
