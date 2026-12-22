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

## Latest list — 2026-12-22 19:20 UTC

New packages created between 2026-12-22 18:20 UTC and 2026-12-22 19:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-22T19-20-08-283493Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-22 18:21:22 | [chekit/chekit-php](https://www.nuget.org/packages/chekit%2Fchekit-php) | v1.0.0 | RD Projects | PHP client for the Chekit API: Armenian fiscal receipts (SRC e-HDM) for online… |
| 2026-12-22 18:27:15 | [skrynya/laravel-settings](https://www.nuget.org/packages/skrynya%2Flaravel-settings) | 2026.12.1 | Serhii Nekhaienko | Typed, scoped database settings for Laravel. |
| 2026-12-22 18:47:36 | [cengizkemec/flarum-ext-ai-agent](https://www.nuget.org/packages/cengizkemec%2Fflarum-ext-ai-agent) | 1.1.0 |  | Let an AI agent manage a Flarum 2.1 forum through expiring API keys with full o… |
| 2026-12-22 18:53:17 | [diepxuan/laravel-catalog](https://www.nuget.org/packages/diepxuan%2Flaravel-catalog) | 3.3.6 | Tran Ngoc Duc | Catalog package for DXPanel |
| 2026-12-22 19:01:23 | [stijnhau/recaptcha-bundle](https://www.nuget.org/packages/stijnhau%2Frecaptcha-bundle) | v0.1.0 |  | Google reCAPTCHA v3 for Symfony forms and JSON APIs: a form field that checks i… |
| 2026-12-22 19:06:59 | [tsitsishvili/audit-file](https://www.nuget.org/packages/tsitsishvili%2Faudit-file) | v1.0.0 | tsitsishvili | The file storage driver for Elastic Audit: HTTP and activity audit logs in dail… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
