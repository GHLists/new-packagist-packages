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

## Latest list — 2026-12-28 11:18 UTC

New packages created between 2026-12-28 10:19 UTC and 2026-12-28 11:18 UTC.

[Full CSV](data/new-packagist-packages-2026-12-28T11-18-55-204663Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-28 10:21:38 | [patrickpietens/laravel-resource-ts](https://www.nuget.org/packages/patrickpietens%2Flaravel-resource-ts) | v0.2.0 | Patrick Pietens | Transform Laravel API Resources into TypeScript type definitions |
| 2026-12-28 10:31:27 | [a-sabagh/persian-national-id-validation](https://www.nuget.org/packages/a-sabagh%2Fpersian-national-id-validation) | v1.1.0 |  | Framework-agnostic PHP validation for Iranian natural and legal person national… |
| 2026-12-28 10:55:33 | [concept24/fedex](https://www.nuget.org/packages/concept24%2Ffedex) | v1.0.0 | Concept24 | FedEx REST API client for Laravel: shipments with PDF labels, cancellation and… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
