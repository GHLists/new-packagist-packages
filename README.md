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

## Latest list — 2026-12-04 00:19 UTC

New packages created between 2026-12-03 23:21 UTC and 2026-12-04 00:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-04T00-19-35-944013Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-03 23:54:38 | [ruvelo/laravel-consent](https://www.nuget.org/packages/ruvelo%2Flaravel-consent) | v1.0.0 | François Bultez | A simple cookie-consent banner for Laravel that drives Google Consent Mode v2:… |
| 2026-12-04 00:00:43 | [ruvelo/laravel-unsubscribe](https://www.nuget.org/packages/ruvelo%2Flaravel-unsubscribe) | v1.0.0 | François Bultez | One-click unsubscribe (RFC 8058) and a simple email preferences page for Larave… |
| 2026-12-04 00:02:31 | [ruvelo/laravel-status-page](https://www.nuget.org/packages/ruvelo%2Flaravel-status-page) | v1.0.0 | François Bultez | A public status page for Laravel: components, incidents with updates, planned m… |
| 2026-12-04 00:06:29 | [ruvelo/laravel-social-cards](https://www.nuget.org/packages/ruvelo%2Flaravel-social-cards) | v1.0.0 | François Bultez | Share images for your Laravel pages: one Blade tag adds the Open Graph and X ca… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
