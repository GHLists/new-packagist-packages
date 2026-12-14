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

## Latest list — 2026-12-14 17:20 UTC

New packages created between 2026-12-14 16:19 UTC and 2026-12-14 17:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-14T17-20-35-361796Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-14 16:47:57 | [joelbutcher/billing](https://www.nuget.org/packages/joelbutcher%2Fbilling) | v0.1.0 |  | Framework-agnostic, event-sourced billing and payment orchestration core (a Lar… |
| 2026-12-14 16:48:07 | [tarostarot/craft-taros-tarot](https://www.nuget.org/packages/tarostarot%2Fcraft-taros-tarot) | 1.0.0 | Taro Schenker | Offline 78-card Rider-Waite-Smith daily tarot card & three-card spread Twig wid… |
| 2026-12-14 17:08:01 | [alibabacloud/workorder-20210510](https://www.nuget.org/packages/alibabacloud%2Fworkorder-20210510) | 1.0.0 | Alibaba Cloud SDK | Alibaba Cloud Workorder (20210510) SDK Library for PHP |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
