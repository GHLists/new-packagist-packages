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

## Latest list — 2026-12-30 19:19 UTC

New packages created between 2026-12-30 18:21 UTC and 2026-12-30 19:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-30T19-19-30-32289Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-30 18:37:57 | [quemailer/quemailer-laravel](https://www.nuget.org/packages/quemailer%2Fquemailer-laravel) | v0.1.0 | QueMailer | Official Laravel SDK for QueMailer, a transactional email API. Ships a mail dri… |
| 2026-12-30 18:40:34 | [adachsoft/dashboard-layout](https://www.nuget.org/packages/adachsoft%2Fdashboard-layout) | v0.1.1 | Arkadiusz Adach | Shared and personal dashboard layouts with validation and a storage port. |
| 2026-12-30 18:40:35 | [quemailer/quemailer-php](https://www.nuget.org/packages/quemailer%2Fquemailer-php) | v0.1.0 | QueMailer | Official PHP SDK for QueMailer, a transactional email API. |
| 2026-12-30 18:53:26 | [stijnhau/request-guard-bundle](https://www.nuget.org/packages/stijnhau%2Frequest-guard-bundle) | v0.1.0 |  | Rate limits every write in a Symfony app in one place: an allowance per user, a… |
| 2026-12-30 19:03:28 | [blackpig-creatif/truchement](https://www.nuget.org/packages/blackpig-creatif%2Ftruchement) | v1.0.0 | Stuart Hallewell | Translatable fields for Filament v5, at any depth |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
