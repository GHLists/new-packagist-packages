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

## Latest list — 2026-12-16 08:20 UTC

New packages created between 2026-12-16 07:22 UTC and 2026-12-16 08:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-16T08-20-57-320235Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-16 07:27:41 | [vergil-lai/lexsift](https://www.nuget.org/packages/vergil-lai%2Flexsift) | v0.3.0 | Vergil | PHP extension for fast keyword and phrase matching using Aho–Corasick. |
| 2026-12-16 07:30:12 | [mercator/wn-securityheaders-plugin](https://www.nuget.org/packages/mercator%2Fwn-securityheaders-plugin) | v1.5.1 | Helmut Kaufmann | HTTP security headers and Content Security Policy for Winter CMS |
| 2026-12-16 07:34:12 | [vandalorumrex/yii2-grid](https://www.nuget.org/packages/vandalorumrex%2Fyii2-grid) | v3.5.4 | Kartik Visweswaran | Yii 2 GridView on steroids. Various enhancements and utilities for the Yii 2.0… |
| 2026-12-16 07:52:22 | [spacecatninja/bling](https://www.nuget.org/packages/spacecatninja%2Fbling) | 1.0.1 | SPACECATNINJA | Because grey is for other people. |
| 2026-12-16 07:53:58 | [surfacephp/admob](https://www.nuget.org/packages/surfacephp%2Fadmob) | v0.1.0 |  | Google Mobile Ads for SurfacePHP on Android and iOS |
| 2026-12-16 07:54:25 | [mibtech/aggregate-bundle](https://www.nuget.org/packages/mibtech%2Faggregate-bundle) | v0.1.0 |  | Aggregate endpoints (group by, sums, intervals, totals) for API Platform resour… |
| 2026-12-16 08:02:08 | [super-kernel/mysql](https://www.nuget.org/packages/super-kernel%2Fmysql) | 1.0.0-rc.11 |  | MySQL integration for SuperKernel. |
| 2026-12-16 08:09:35 | [n445/symfony-cve-profiler](https://www.nuget.org/packages/n445%2Fsymfony-cve-profiler) | v1.0.0 |  | CVE audit of Composer, Yarn and npm dependencies, shown in the Symfony profiler |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
