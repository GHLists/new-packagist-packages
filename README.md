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

## Latest list — 2026-12-20 16:21 UTC

New packages created between 2026-12-20 15:19 UTC and 2026-12-20 16:21 UTC.

[Full CSV](data/new-packagist-packages-2026-12-20T16-21-35-741364Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-20 15:23:32 | [gouveatech/console](https://www.nuget.org/packages/gouveatech%2Fconsole) | v0.1.1 | Angelo Gouvea | A PHP-first command line application library for the GouveaTech Framework. |
| 2026-12-20 15:23:38 | [vnrlabs/identity-ui](https://www.nuget.org/packages/vnrlabs%2Fidentity-ui) | v1.0.0 |  | Browser session sign-in and sign-out for Beehive. |
| 2026-12-20 15:28:00 | [vnrlabs/access-control-ui](https://www.nuget.org/packages/vnrlabs%2Faccess-control-ui) | v1.0.0 |  | Browser administration for Beehive Access Control. |
| 2026-12-20 15:28:58 | [vps4you/sdk](https://www.nuget.org/packages/vps4you%2Fsdk) | v2.2.0 |  | Official zero-dependency PHP 8.1+ SDK for the VPS4You REST API v2. |
| 2026-12-20 15:48:48 | [octavideo/octavideo-php](https://www.nuget.org/packages/octavideo%2Foctavideo-php) | v0.1.0 | OctaVideo | OctaVideo's PHP SDK: one-time playback passwords (OTPs) for secure video, and u… |
| 2026-12-20 15:59:24 | [vnrlabs/platform-audit-ui](https://www.nuget.org/packages/vnrlabs%2Fplatform-audit-ui) | v1.0.0 |  | Protected audit history for the Beehive administration shell. |
| 2026-12-20 16:04:52 | [artetecha/publishing-desk](https://www.nuget.org/packages/artetecha%2Fpublishing-desk) | v0.1.0 | ArteTecha | Lets any MCP-capable AI assistant hand a finished article to WordPress: blocks,… |
| 2026-12-20 16:06:51 | [clesson-de/silverstripe-cookie-consent](https://www.nuget.org/packages/clesson-de%2Fsilverstripe-cookie-consent) | 0.1.0 | Kai Feldmaier | Show a free, self-hosted cookie consent banner in Silverstripe CMS and let edit… |
| 2026-12-20 16:15:03 | [motownict/ux-disclosure](https://www.nuget.org/packages/motownict%2Fux-disclosure) | v0.2.0 | Motown ICT | Smooth opening and closing of native details elements, with an open all / close… |
| 2026-12-20 16:15:03 | [motownict/ux-stepper](https://www.nuget.org/packages/motownict%2Fux-stepper) | v0.2.0 | Motown ICT | A themeable stepper that enhances a native number input with decrease and incre… |
| 2026-12-20 16:15:03 | [motownict/ux-viewer](https://www.nuget.org/packages/motownict%2Fux-viewer) | v0.2.0 | Motown ICT | A themeable photo viewer that opens the images of a gallery full screen: Stimul… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
