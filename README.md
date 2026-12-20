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

## Latest list — 2026-12-20 09:19 UTC

New packages created between 2026-12-20 08:21 UTC and 2026-12-20 09:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-20T09-19-33-127813Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-20 08:22:32 | [vnrlabs/platform-contracts](https://www.nuget.org/packages/vnrlabs%2Fplatform-contracts) | v1.0.0 |  | Framework-neutral contracts for the Beehive platform. |
| 2026-12-20 08:48:03 | [se7enxweb/ibexa-xmltext-fieldtype](https://www.nuget.org/packages/se7enxweb%2Fibexa-xmltext-fieldtype) | 3.0.0.1 | Netgen; eZ dev-team & eZ Comm… | XmlText field type implementation for Ibexa OSS |
| 2026-12-20 08:49:12 | [adachsoft/workflow-step-uhc](https://www.nuget.org/packages/adachsoft%2Fworkflow-step-uhc) | v0.1.0 | Arkadiusz Adach | UHC deployment workflow steps for PHP applications. |
| 2026-12-20 09:03:09 | [skolaria/laravel-permission-kit](https://www.nuget.org/packages/skolaria%2Flaravel-permission-kit) | v0.1.0 |  | Generate, sync and enforce Spatie permissions by scanning controller methods. |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
