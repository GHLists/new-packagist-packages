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

## Latest list — 2026-12-28 16:21 UTC

New packages created between 2026-12-28 15:21 UTC and 2026-12-28 16:21 UTC.

[Full CSV](data/new-packagist-packages-2026-12-28T16-21-15-234328Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-28 15:22:49 | [growwithai/website-connector](https://www.nuget.org/packages/growwithai%2Fwebsite-connector) | v1.0.0 |  | Official GrowWithAI Custom Website Connector SDK for PHP and Laravel implementi… |
| 2026-12-28 15:32:35 | [omid.sandi/laravel-media](https://www.nuget.org/packages/omid.sandi%2Flaravel-media) | v1.0.0 |  | Media library API for the Omid Vue picker |
| 2026-12-28 15:39:34 | [mxsomu/fivelaverify-sdk](https://www.nuget.org/packages/mxsomu%2Ffivelaverify-sdk) | v1.0.0 | 5LA Cloud | Zero-dependency server-side SDK for 5laVerify captcha token validation. |
| 2026-12-28 15:44:49 | [se7enxweb/email-validator](https://www.nuget.org/packages/se7enxweb%2Femail-validator) | 3.2.7 | Eduardo Gulias Davis; 7x | A library for validating emails against several RFCs (se7enxweb fork of egulias… |
| 2026-12-28 15:46:15 | [sunrice/notifications](https://www.nuget.org/packages/sunrice%2Fnotifications) | v0.1.0 |  | Event-driven email templates for Laravel and Sunrice |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
