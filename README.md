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

## Latest list — 2026-12-07 11:18 UTC

New packages created between 2026-12-07 10:21 UTC and 2026-12-07 11:18 UTC.

[Full CSV](data/new-packagist-packages-2026-12-07T11-18-47-340905Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-07 10:31:22 | [pharaonic/laravel-categories](https://www.nuget.org/packages/pharaonic%2Flaravel-categories) | 13.0.1 | Moamen Eltouny (Raggi) | Hierarchical, typed categories for any Laravel Eloquent model: a closure-table… |
| 2026-12-07 10:32:29 | [klsoft/yii3-cms-admin-bootstrap5](https://www.nuget.org/packages/klsoft%2Fyii3-cms-admin-bootstrap5) | 1.0.0 |  | This package provides the administrative part of the Yii3 CMS, which is built u… |
| 2026-12-07 10:35:43 | [klsoft/yii3-cms-site-bootstrap5](https://www.nuget.org/packages/klsoft%2Fyii3-cms-site-bootstrap5) | 1.0.0 |  | The package provides a website built using the Bootstrap 5 framework and manage… |
| 2026-12-07 10:51:56 | [pteal79/document-picker](https://www.nuget.org/packages/pteal79%2Fdocument-picker) | 1.0.0 | Peter Teal | System document picker (UIDocumentPickerViewController) for NativePHP Mobile: p… |
| 2026-12-07 10:55:24 | [pteal79/bottom-tab-bar](https://www.nuget.org/packages/pteal79%2Fbottom-tab-bar) | 1.0.0 | Peter Teal | Bottom tab bar with icons for NativePHP Mobile on iPad, where iPadOS otherwise… |
| 2026-12-07 11:17:44 | [adachsoft/automation-workflow-run-action](https://www.nuget.org/packages/adachsoft%2Fautomation-workflow-run-action) | v0.1.0 | Arkadiusz Adach | Adds an asynchronous workflow launch action to automation schedules. |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
