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

## Latest list — 2026-12-26 21:21 UTC

New packages created between 2026-12-26 20:19 UTC and 2026-12-26 21:21 UTC.

[Full CSV](data/new-packagist-packages-2026-12-26T21-21-59-090156Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-26 20:22:35 | [dynamikasolucoesweb/laravel-uploads](https://www.nuget.org/packages/dynamikasolucoesweb%2Flaravel-uploads) | v1.1.0 | Dynamika Soluções Web | Uploads para sistemas Laravel com Spatie MediaLibrary: imagens em WebP sem meta… |
| 2026-12-26 20:26:45 | [andreybolonin/ext-highs](https://www.nuget.org/packages/andreybolonin%2Fext-highs) | v0.1.0 |  | Binary resource allocation for PHP using the HiGHS C API |
| 2026-12-26 20:28:41 | [pushimo/pushimo-magento2](https://www.nuget.org/packages/pushimo%2Fpushimo-magento2) | v1.1.0 |  | Official Pushimo module for Magento 2 and Adobe Commerce: new orders, customers… |
| 2026-12-26 20:35:31 | [pushimo/pushimo-laravel-dashboard](https://www.nuget.org/packages/pushimo%2Fpushimo-laravel-dashboard) | v1.1.0 |  | Laravel notification dashboard for Pushimo: get errors, failed jobs, logins and… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
