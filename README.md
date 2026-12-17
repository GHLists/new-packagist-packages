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

## Latest list — 2026-12-17 08:19 UTC

New packages created between 2026-12-17 07:22 UTC and 2026-12-17 08:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-17T08-19-42-805005Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-17 07:56:09 | [mhinspeya/module-plugin-monitor](https://www.nuget.org/packages/mhinspeya%2Fmodule-plugin-monitor) | 1.0.0 | MHinspeya | Central Magento 2 Admin monitoring solution for tracking MHinspeya plugin insta… |
| 2026-12-17 07:58:30 | [mhinspeya/module-monitor-client](https://www.nuget.org/packages/mhinspeya%2Fmodule-monitor-client) | 1.0.0 | MHinspeya | Lightweight read-only Magento 2 agent exposing authenticated MHinspeya module v… |
| 2026-12-17 08:04:21 | [psr-components/log](https://www.nuget.org/packages/psr-components%2Flog) | 0.4.0 |  | A small, strict PSR-3 logger for PHP 8.5, with line and JSON output and a fake… |
| 2026-12-17 08:13:45 | [in-square/opendxp-comments-bundle](https://www.nuget.org/packages/in-square%2Fopendxp-comments-bundle) | v1.0.0 | InSquare | Comments bundle for OpenDXP with moderation, admin replies and notifications. |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
