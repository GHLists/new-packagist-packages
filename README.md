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

## Latest list — 2026-12-07 02:19 UTC

New packages created between 2026-12-07 01:19 UTC and 2026-12-07 02:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-07T02-19-24-088879Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-07 01:26:17 | [floor9design/laravel-json-api-auth](https://www.nuget.org/packages/floor9design%2Flaravel-json-api-auth) | 1.0.1 | Rick Morice | Add easy to use JSON:API based authentication in the Laravel framework |
| 2026-12-07 01:29:08 | [clause-eight/ato-redact](https://www.nuget.org/packages/clause-eight%2Fato-redact) | v0.2.0 |  | Masks EU personal data in log records at runtime, confirmed by check digits. Mo… |
| 2026-12-07 01:59:42 | [alibabacloud/agenthitldata-20260810](https://www.nuget.org/packages/alibabacloud%2Fagenthitldata-20260810) | 1.0.0 | Alibaba Cloud SDK | Alibaba Cloud AgentHITLData (20260810) SDK Library for PHP |
| 2026-12-07 02:15:01 | [stougeiro/app](https://www.nuget.org/packages/stougeiro%2Fapp) | v0.1.0 | stougeiro | A small PHP 8.3 modular application foundation for shared hosting. |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
