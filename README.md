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

## Latest list — 2026-12-19 12:22 UTC

New packages created between 2026-12-19 11:22 UTC and 2026-12-19 12:22 UTC.

[Full CSV](data/new-packagist-packages-2026-12-19T12-22-17-797468Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-19 11:32:29 | [zellwo/sdk](https://www.nuget.org/packages/zellwo%2Fsdk) | v0.1.0 |  | Native PHP client for the Zellwo Basic API |
| 2026-12-19 11:33:23 | [carissa-io/analytics](https://www.nuget.org/packages/carissa-io%2Fanalytics) | v0.1.0 | Carissa | Cookie-less analytics for Carissa from your PHP server: send events with your a… |
| 2026-12-19 11:38:25 | [b13/lost-found](https://www.nuget.org/packages/b13%2Flost-found) | 1.0.0 | b13 GmbH | Track and triage 404 errors in TYPO3: capture, filter, and clean up broken URLs… |
| 2026-12-19 11:41:06 | [madorin/barcode](https://www.nuget.org/packages/madorin%2Fbarcode) | 0.1.0 | Marcodor | Barcode generator in pure PHP: no dependencies, no extensions; QR code, SVG and… |
| 2026-12-19 11:54:17 | [cycle/skills](https://www.nuget.org/packages/cycle%2Fskills) | 1.0.0 | Aleksei Gagarin | AI agent skills for building PHP applications with Cycle ORM |
| 2026-12-19 11:54:18 | [worldcash/worldcash-php](https://www.nuget.org/packages/worldcash%2Fworldcash-php) | v1.1.0 | EURO INVESTING PAY LTD | Official PHP library for the World Cash API |
| 2026-12-19 12:07:10 | [sw6dock/core](https://www.nuget.org/packages/sw6dock%2Fcore) | 1.0.0 | Sw6Dock | Sw6Dock app support for Shopware 6: the extension manifest and push notificatio… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
