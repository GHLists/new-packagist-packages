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

## Latest list — 2026-12-02 17:20 UTC

New packages created between 2026-12-02 16:20 UTC and 2026-12-02 17:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-02T17-20-07-231182Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-02 16:25:14 | [zdenekgebauer/zbozi-cz-feed](https://www.nuget.org/packages/zdenekgebauer%2Fzbozi-cz-feed) | 1.0.0 | Zdenek Gebauer | Create product XML feed for Zbozi.cz |
| 2026-12-02 16:25:22 | [kamal-abouzayed/recommend-kit](https://www.nuget.org/packages/kamal-abouzayed%2Frecommend-kit) | v0.1.0 |  | Self-hosted catalog recommendations for Laravel using CPU implicit ALS. |
| 2026-12-02 16:48:54 | [zdenekgebauer/google-merchant-feed](https://www.nuget.org/packages/zdenekgebauer%2Fgoogle-merchant-feed) | 1.0.0 | Zdenek Gebauer | Create product XML feed for Google Merchant Center |
| 2026-12-02 16:55:20 | [klsoft/yii3-cms-site-bootstrap5](https://www.nuget.org/packages/klsoft%2Fyii3-cms-site-bootstrap5) | 1.0.0 |  | The package provides a website built using the Bootstrap 5 framework and manage… |
| 2026-12-02 16:56:34 | [spline/maker](https://www.nuget.org/packages/spline%2Fmaker) | v0.1.0 | Maarten Thiebou | Code generators for any project that uses Doctrine ORM: make:entity with entity… |
| 2026-12-02 17:04:01 | [pushinbr/pam-crawl](https://www.nuget.org/packages/pushinbr%2Fpam-crawl) | v0.1.2 |  | Fast, browserless web crawler and scraper for PHP on PAM: clean Markdown for LL… |
| 2026-12-02 17:07:23 | [klsoft/yii3-cms](https://www.nuget.org/packages/klsoft%2Fyii3-cms) | 1.0.0 |  | A content management system based on the Yii3 framework that uses the Doctrine… |
| 2026-12-02 17:11:32 | [pushinbr/pam-crawl-browser](https://www.nuget.org/packages/pushinbr%2Fpam-crawl-browser) | v0.1.1 |  | JavaScript renderer plugin for pushinbr/pam-crawl: headless Chrome and Lightpan… |
| 2026-12-02 17:13:05 | [appinitdev/core](https://www.nuget.org/packages/appinitdev%2Fcore) | v8.0.0 |  | 6 scalar AppInitDev functions for PHP |
| 2026-12-02 17:14:13 | [appinitdev/process-client](https://www.nuget.org/packages/appinitdev%2Fprocess-client) | v6.0.0 |  | Cliente PHP para AppInitDev Processing API |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
