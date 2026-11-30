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

## Latest list — 2026-11-30 13:19 UTC

New packages created between 2026-11-30 12:19 UTC and 2026-11-30 13:19 UTC.

[Full CSV](data/new-packagist-packages-2026-11-30T13-19-47-589175Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-11-30 12:28:02 | [westyx/nexus](https://www.nuget.org/packages/westyx%2Fnexus) | v0.21.1 |  | Westyx Nexus PHP SDK - secrets, configs and feature flags |
| 2026-11-30 12:30:32 | [falconmedia/magento2-bundle-deals](https://www.nuget.org/packages/falconmedia%2Fmagento2-bundle-deals) | 1.0.0 |  | Bundle deals with configurable products: rule-based product sets on the product… |
| 2026-11-30 12:31:23 | [falconmedia/magento2-linked-variants](https://www.nuget.org/packages/falconmedia%2Fmagento2-linked-variants) | 1.0.0 |  | Links products that are variants of each other, such as colours, sizes or scent… |
| 2026-11-30 12:56:03 | [runapi-ai/gpt-image-2.6](https://www.nuget.org/packages/runapi-ai%2Fgpt-image-2.6) | v0.2.0 | RunAPI | RunAPI GPT Image 2.6 Composer package for PHP applications |
| 2026-11-30 12:56:04 | [runapi-ai/ltx-video](https://www.nuget.org/packages/runapi-ai%2Fltx-video) | v0.0.1 | RunAPI | RunAPI LTX Video Composer package for PHP applications |
| 2026-11-30 12:58:28 | [voyanara/rekvizit](https://www.nuget.org/packages/voyanara%2Frekvizit) | 0.1.0 | Voyanara | Russian requisites for PHP: offline Bank of Russia BIC directory (ED807) and va… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
