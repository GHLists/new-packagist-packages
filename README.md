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

## Latest list — 2026-12-24 04:20 UTC

New packages created between 2026-12-24 03:20 UTC and 2026-12-24 04:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-24T04-20-30-728669Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-24 03:41:57 | [diepxuan/laravel-catalog](https://www.nuget.org/packages/diepxuan%2Flaravel-catalog) | 3.4.7 | Tran Ngoc Duc | Catalog package for DXPanel |
| 2026-12-24 04:09:52 | [easybdit/easysslcommerz](https://www.nuget.org/packages/easybdit%2Feasysslcommerz) | v1.0.0 | Md Murad Hosen | SSLCommerz payment gateway for Laravel 9, 10, 11, 12 and 13. Hosted checkout, I… |
| 2026-12-24 04:11:11 | [uams-web/aether-campus-wayfinding](https://www.nuget.org/packages/uams-web%2Faether-campus-wayfinding) | v0.1.0 | UAMS Web Services; Josh Daugh… | Accessible campus wayfinding for Statamic: a place directory, outdoor routes, f… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
