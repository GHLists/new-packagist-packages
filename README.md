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

## Latest list — 2026-12-23 05:19 UTC

New packages created between 2026-12-23 04:22 UTC and 2026-12-23 05:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-23T05-19-13-799039Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-23 04:26:18 | [pushimo/pushimo-magento2](https://www.nuget.org/packages/pushimo%2Fpushimo-magento2) | v1.0.0 |  | Official Pushimo module for Magento 2 and Adobe Commerce: new orders, customers… |
| 2026-12-23 04:46:53 | [hamzi/mooring](https://www.nuget.org/packages/hamzi%2Fmooring) | v0.2.2 | Hamzi | Zero-config offline mode & automatic background sync for any Laravel applicatio… |
| 2026-12-23 05:09:12 | [exora/exora](https://www.nuget.org/packages/exora%2Fexora) | 1.0.0 |  | Exora Framework - lightweight PHP + JavaScript framework with a Laravel-like AP… |
| 2026-12-23 05:10:50 | [iftekharmahmudhimu-coder/laravel-countersign](https://www.nuget.org/packages/iftekharmahmudhimu-coder%2Flaravel-countersign) | v0.1.0 | iftekharmahmudhimu-coder | Human approval for AI agent actions in Laravel: roles, multiple approvers, sepa… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
