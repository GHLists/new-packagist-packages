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

## Latest list — 2026-12-20 14:19 UTC

New packages created between 2026-12-20 13:22 UTC and 2026-12-20 14:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-20T14-19-12-55012Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-20 13:34:11 | [paymos/flight-paymos](https://www.nuget.org/packages/paymos%2Fflight-paymos) | v1.0.0 | Paymos Labs | FlightPHP v3 plugin for Paymos Merchant API v1 payments, payouts, and fail-clos… |
| 2026-12-20 13:40:59 | [adachsoft/workflow-worker](https://www.nuget.org/packages/adachsoft%2Fworkflow-worker) | v0.1.0 | Arkadiusz Adach | A manually advanced local worker pool for workflow runs. |
| 2026-12-20 14:08:53 | [survos/render-php](https://www.nuget.org/packages/survos%2Frender-php) | 2.47.40 |  | PSR-18 client for Render speech and scene requests, status and completion notif… |
| 2026-12-20 14:08:54 | [survos/render-bundle](https://www.nuget.org/packages/survos%2Frender-bundle) | 2.47.40 |  | Symfony configuration and Messenger notifications for Render |
| 2026-12-20 14:10:34 | [resumesats/proofrehearse](https://www.nuget.org/packages/resumesats%2Fproofrehearse) | v1.0.0 |  | A WordPress shortcode for practicing concise STAR interview answers. |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
