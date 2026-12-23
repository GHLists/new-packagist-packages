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

## Latest list — 2026-12-23 19:20 UTC

New packages created between 2026-12-23 18:22 UTC and 2026-12-23 19:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-23T19-20-06-068184Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-23 18:28:52 | [idempotencykit/sqlite](https://www.nuget.org/packages/idempotencykit%2Fsqlite) | v0.1.0-beta.1 |  | Local file-backed SQLite Standard and Transactional idempotency provider for PHP |
| 2026-12-23 18:34:18 | [idempotencykit/sqlserver](https://www.nuget.org/packages/idempotencykit%2Fsqlserver) | v0.1.0-beta.1 |  | SQL Server Standard and Transactional idempotency provider for PHP |
| 2026-12-23 18:39:47 | [eugene-erg/sessions](https://www.nuget.org/packages/eugene-erg%2Fsessions) | v0.1.0 |  | Remembers who has signed in: opaque tokens in a cookie, a list of the sign-ins… |
| 2026-12-23 18:44:34 | [idempotencykit/laravel](https://www.nuget.org/packages/idempotencykit%2Flaravel) | v0.1.0-beta.1 |  | Laravel middleware for IdempotencyKit HTTP v1 |
| 2026-12-23 18:48:16 | [goldnead/statamic-tickets](https://www.nuget.org/packages/goldnead%2Fstatamic-tickets) | v0.1.0 | Adrian Goldner | Sell event tickets on your own Statamic site: capacity that cannot be oversold,… |
| 2026-12-23 18:50:48 | [genie/hd-image](https://www.nuget.org/packages/genie%2Fhd-image) | v1.0.0 |  | Generate multi-resolution tiled images for high-resolution image viewing |
| 2026-12-23 18:59:07 | [skrynya/laravel-form-schema](https://www.nuget.org/packages/skrynya%2Flaravel-form-schema) | 2026.12.1 | Serhii Nekhaienko | Declarative frontend-independent form schemas from PHP model attributes. |
| 2026-12-23 19:02:12 | [venne-app/venne-php](https://www.nuget.org/packages/venne-app%2Fvenne-php) | v0.1.1 | Venne | Official PHP SDK for the Venne API which provides real-time fraud intelligence. |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
