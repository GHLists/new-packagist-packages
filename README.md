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

## Latest list — 2026-12-11 15:20 UTC

New packages created between 2026-12-11 14:21 UTC and 2026-12-11 15:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-11T15-20-32-028339Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-11 14:30:08 | [survos/legislators-bundle](https://www.nuget.org/packages/survos%2Flegislators-bundle) | 2.47.18 |  | Members of the US Congress, presidents and vice presidents since 1789 from a Du… |
| 2026-12-11 14:37:16 | [nonini/icinga-cli-daemon](https://www.nuget.org/packages/nonini%2Ficinga-cli-daemon) | v0.5.0 |  | Helpers for Icinga CLI Daemons |
| 2026-12-11 14:48:26 | [se7enxweb/clone.digg.one](https://www.nuget.org/packages/se7enxweb%2Fclone.digg.one) | v0.9.1.1 | Exponential Foundation; 7x | diggClone: the complete social news website behind digg.one (submit, digg, upco… |
| 2026-12-11 14:51:00 | [nonini/socket](https://www.nuget.org/packages/nonini%2Fsocket) | v0.6.0 | Thomas Gelf | Helpful ReactPHP socket utility classes |
| 2026-12-11 14:52:26 | [hsrcpay/hsrcpay-php](https://www.nuget.org/packages/hsrcpay%2Fhsrcpay-php) | v1.0.0 | Phine Up LLC | Official PHP SDK for HSRCPay: payments, customers, catalog, checkout, subscript… |
| 2026-12-11 14:54:46 | [alexhurin/pelastic-search](https://www.nuget.org/packages/alexhurin%2Fpelastic-search) | v1.0.0 | Alex Hurin | A lightweight PHP Elasticsearch analog with BM25 ranking, multibyte fuzzy searc… |
| 2026-12-11 15:02:53 | [klxm/maps](https://www.nuget.org/packages/klxm%2Fmaps) | 1.0.0-beta.2 | Thomas Skerbis; KLXM Crossmed… | Vector maps for REDAXO 6 with MapLibre GL – no API key, every request through t… |
| 2026-12-11 15:08:10 | [juacas/moodle-mod_listgrades](https://www.nuget.org/packages/juacas%2Fmoodle-mod_listgrades) | v1.2.3 | Juan Pablo de Castro | Publish selected Moodle grades with privacy-aware statistics and a traceable re… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
