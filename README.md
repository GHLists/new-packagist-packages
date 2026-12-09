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

## Latest list — 2026-12-09 13:20 UTC

New packages created between 2026-12-09 12:19 UTC and 2026-12-09 13:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-09T13-20-42-13169Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-09 12:41:15 | [web-intelligence-lab/context-php-jobs](https://www.nuget.org/packages/web-intelligence-lab%2Fcontext-php-jobs) | v0.1.0 | Web Intelligence Lab | High-level job-extraction wrapper around the official Context.dev PHP SDK. Scra… |
| 2026-12-09 12:55:39 | [marciopaiva/infinispan-psr](https://www.nuget.org/packages/marciopaiva%2Finfinispan-psr) | v0.1.0 |  | PSR-16 and PSR-6 caches and a PHP session handler for Infinispan and Red Hat Da… |
| 2026-12-09 13:04:35 | [adachsoft/job-offer-filter-keywords](https://www.nuget.org/packages/adachsoft%2Fjob-offer-filter-keywords) | v0.1.0 | Arkadiusz Adach | Keyword-based filtering for job offers using configurable keyword providers. |
| 2026-12-09 13:05:23 | [b10k/craft-bynder-assets](https://www.nuget.org/packages/b10k%2Fcraft-bynder-assets) | 1.0.0 | b10k | Bynder assets in Craft’s own Assets: a read-only volume kept in sync with Bynde… |
| 2026-12-09 13:05:23 | [b10k/craft-dam](https://www.nuget.org/packages/b10k%2Fcraft-dam) | 1.0.0 | b10k | Shared core for b10k DAM connectors for Craft CMS: the asset model, the picker… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
