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

## Latest list — 2026-12-06 12:22 UTC

New packages created between 2026-12-06 11:20 UTC and 2026-12-06 12:22 UTC.

[Full CSV](data/new-packagist-packages-2026-12-06T12-22-02-70745Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-06 11:28:54 | [klsoft/yii3-cms-site-bootstrap5](https://www.nuget.org/packages/klsoft%2Fyii3-cms-site-bootstrap5) | 1.0.0 |  | The package provides a website built using the Bootstrap 5 framework and manage… |
| 2026-12-06 11:39:11 | [ecomdev-uz/laravel-webhook-idempotency](https://www.nuget.org/packages/ecomdev-uz%2Flaravel-webhook-idempotency) | v1.0.0 | Shokhrukh Ruziev | Laravel adapter for ecomdev-uz/webhook-idempotency providing database and Redis… |
| 2026-12-06 12:07:11 | [kraenzle-ritter/format-validation](https://www.nuget.org/packages/kraenzle-ritter%2Fformat-validation) | v0.1.1 | Kraenzle & Ritter | Is a file what it says, and intact? Format validation and characteristics for d… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
