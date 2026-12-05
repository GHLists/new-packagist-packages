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

## Latest list — 2026-12-05 13:21 UTC

New packages created between 2026-12-05 12:20 UTC and 2026-12-05 13:21 UTC.

[Full CSV](data/new-packagist-packages-2026-12-05T13-21-11-097955Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-05 12:28:38 | [eii/filament-field-guide](https://www.nuget.org/packages/eii%2Ffilament-field-guide) | v1.0.0 |  | Add contextual learn-more links and rich help modals to Filament form fields. |
| 2026-12-05 12:47:29 | [pricebell/sdk](https://www.nuget.org/packages/pricebell%2Fsdk) | v0.1.0 | PriceBell | Official PHP SDK for the PriceBell Google Shopping price tracking API. |
| 2026-12-05 12:49:16 | [ohspotted/sdk](https://www.nuget.org/packages/ohspotted%2Fsdk) | v0.1.0 | OhSpotted | Official PHP SDK for the OhSpotted LinkedIn change tracking API. |
| 2026-12-05 12:51:31 | [inovector/xoauth](https://www.nuget.org/packages/inovector%2Fxoauth) | v0.1.0 |  | Modern PHP client for the X API (formerly Twitter): OAuth 2.0 with PKCE, token… |
| 2026-12-05 12:57:01 | [ecomdev-uz/webhook-idempotency](https://www.nuget.org/packages/ecomdev-uz%2Fwebhook-idempotency) | v1.0.0 | Shokhrukh Ruziev | At-most-once processing of provider webhooks: claim, replay, take over stale wo… |
| 2026-12-05 13:15:49 | [hitsteps/typo3-analytics](https://www.nuget.org/packages/hitsteps%2Ftypo3-analytics) | 1.0.0 | Hitsteps | Real-time visitor analytics and heatmaps for your TYPO3 site. |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
