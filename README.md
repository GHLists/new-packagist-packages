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

## Latest list — 2027-01-02 17:19 UTC

New packages created between 2027-01-02 16:21 UTC and 2027-01-02 17:19 UTC.

[Full CSV](data/new-packagist-packages-2027-01-02T17-19-27-114692Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2027-01-02 16:39:21 | [erikwang2013/dm-php](https://www.nuget.org/packages/erikwang2013%2Fdm-php) | v1.2.1 | erik | Dameng (DM8) database driver for PHP: Eloquent ORM, think-orm and popular frame… |
| 2027-01-02 16:40:24 | [typephp/tempest](https://www.nuget.org/packages/typephp%2Ftempest) | v1.0.0 |  | Zero-config .tphp discovery, config loading, and AOT dist/ integration for Temp… |
| 2027-01-02 16:46:33 | [erikwang2013/opengauss-php](https://www.nuget.org/packages/erikwang2013%2Fopengauss-php) | v1.2.1 | erik | Huawei openGauss database driver for PHP - Eloquent/Laravel, ThinkPHP/think-orm… |
| 2027-01-02 16:50:58 | [freeframework/core-service-page-controller](https://www.nuget.org/packages/freeframework%2Fcore-service-page-controller) | v1.0.0 | Aleksey Anikeev | A service for displaying 403 and 404 pages or launching a request processing se… |
| 2027-01-02 17:08:03 | [erikwang2013/g-base-php](https://www.nuget.org/packages/erikwang2013%2Fg-base-php) | v1.1.0 | erik | PHP database driver for GBase databases (8a, 8s/8t, 8c) over PDO, with dialect… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
