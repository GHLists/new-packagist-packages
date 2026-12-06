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

## Latest list — 2026-12-06 16:21 UTC

New packages created between 2026-12-06 15:21 UTC and 2026-12-06 16:21 UTC.

[Full CSV](data/new-packagist-packages-2026-12-06T16-21-32-003527Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-06 15:33:12 | [yurba/cmf](https://www.nuget.org/packages/yurba%2Fcmf) | 1.1.2 | Yurba Studio | YurbaCMF: a lightweight, dependency-free auto-CRUD content management framework… |
| 2026-12-06 15:43:12 | [rnc/tiktok-shop](https://www.nuget.org/packages/rnc%2Ftiktok-shop) | v0.1.0 | Roumane & Companies (R&C) | SDK PHP pour l'API Partner TikTok Shop : signature HMAC-SHA256 et verification… |
| 2026-12-06 16:06:51 | [mohamed-haroun/laravel-zid](https://www.nuget.org/packages/mohamed-haroun%2Flaravel-zid) | v0.1.0 | Mohamed Haroun | Laravel client for the Zid (زد) store API: OAuth, products, orders, customers a… |
| 2026-12-06 16:10:14 | [muradcade/laravel_peek](https://www.nuget.org/packages/muradcade%2Flaravel_peek) | v1.0.1 | Murad Cade | Send debug output from Laravel/PHP to the Peek desktop app |
| 2026-12-06 16:15:13 | [octoverse-id/octonomy-php](https://www.nuget.org/packages/octoverse-id%2Foctonomy-php) | v2.0.0 |  | Official PHP SDK for Octonomy — multi-tenant tag management and taxonomy servic… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
