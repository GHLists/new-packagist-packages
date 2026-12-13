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

## Latest list — 2026-12-13 04:18 UTC

New packages created between 2026-12-13 03:18 UTC and 2026-12-13 04:18 UTC.

[Full CSV](data/new-packagist-packages-2026-12-13T04-18-49-177359Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-13 03:33:45 | [ironlined/magento-readiness](https://www.nuget.org/packages/ironlined%2Fmagento-readiness) | v1.0.0 |  | Offline Magento Open Source 2.4.9 migration preflight for dependency constraint… |
| 2026-12-13 03:43:08 | [duyler/yaml](https://www.nuget.org/packages/duyler%2Fyaml) | 1.0.0 | Mikhail Ilinsky | YAML 1.2.2 parser with strict typing |
| 2026-12-13 03:50:29 | [badrush/librenms-grapher](https://www.nuget.org/packages/badrush%2Flibrenms-grapher) | v0.1.1 | BadRush | Clean NOC TV traffic dashboard and custom graph builder plugin for LibreNMS (v2… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
