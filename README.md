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

## Latest list — 2026-12-04 12:19 UTC

New packages created between 2026-12-04 11:20 UTC and 2026-12-04 12:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-04T12-19-35-65844Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-04 11:30:39 | [firith/laravel-converse-google-chat](https://www.nuget.org/packages/firith%2Flaravel-converse-google-chat) | v1.0.1 | Simon Balázs | Google Chat driver for Laravel Converse. |
| 2026-12-04 11:42:38 | [moox/msgraph](https://www.nuget.org/packages/moox%2Fmsgraph) | 5.1 | Moox Developer | Microsoft Graph SDK integration for Laravel — connection registry, authenticate… |
| 2026-12-04 11:42:41 | [moox/mail-outbox](https://www.nuget.org/packages/moox%2Fmail-outbox) | 5.1 | Moox Developer | Queued outbound mail with send logging, size guard, retry classification, and c… |
| 2026-12-04 11:51:33 | [klsoft/yii3-cms-admin-bootstrap5](https://www.nuget.org/packages/klsoft%2Fyii3-cms-admin-bootstrap5) | 1.0.0 |  | This package provides the administrative part of the Yii3 CMS, which is built u… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
