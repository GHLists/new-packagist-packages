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

## Latest list — 2026-12-06 11:20 UTC

New packages created between 2026-12-06 10:19 UTC and 2026-12-06 11:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-06T11-20-16-725751Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-06 10:44:12 | [parad0x/nepal-address](https://www.nuget.org/packages/parad0x%2Fnepal-address) | v1.0.0 |  | Nepal administrative divisions and cascading municipality picker for Laravel. |
| 2026-12-06 10:52:55 | [paymos/craft-commerce](https://www.nuget.org/packages/paymos%2Fcraft-commerce) | 1.0.1 | Paymos | Official Paymos stablecoin payment gateway for Craft Commerce 5.x (USDT, USDC,… |
| 2026-12-06 11:04:50 | [rhyru9/waffle](https://www.nuget.org/packages/rhyru9%2Fwaffle) | 0.1.0 |  | Web Application Firewall untuk PHP: deteksi serangan per parameter (SQLi, XSS,… |
| 2026-12-06 11:11:01 | [klsoft/yii3-cms-admin-bootstrap5](https://www.nuget.org/packages/klsoft%2Fyii3-cms-admin-bootstrap5) | 1.0.0 |  | This package provides the administrative part of the Yii3 CMS, which is built u… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
