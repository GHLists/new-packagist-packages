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

## Latest list — 2026-12-04 20:19 UTC

New packages created between 2026-12-04 19:20 UTC and 2026-12-04 20:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-04T20-19-18-580685Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-04 19:21:53 | [upturnstudio/magento-boost](https://www.nuget.org/packages/upturnstudio%2Fmagento-boost) | 1.0.0 | UpturnStudio | Magento Boost: AI guidelines, agent skills and a local MCP server for coding ag… |
| 2026-12-04 19:38:11 | [tercad/nativephp-firebase-telemetry](https://www.nuget.org/packages/tercad%2Fnativephp-firebase-telemetry) | v1.0.0 | The terCAD team | Firebase Analytics and Crashlytics for NativePHP Mobile apps, with consent-firs… |
| 2026-12-04 20:01:58 | [opportify/laravel](https://www.nuget.org/packages/opportify%2Flaravel) | v0.1.0 | Opportify | Official Laravel package for Opportify Fraud Protection: check sign-ups and for… |
| 2026-12-04 20:06:18 | [drupal/display_builder_uswds](https://www.nuget.org/packages/drupal%2Fdisplay_builder_uswds) | 1.0.0-alpha1 | Jean Valverde | Provide a Display Builder Demo website with USWDS. |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
