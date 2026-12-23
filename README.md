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

## Latest list — 2026-12-23 18:22 UTC

New packages created between 2026-12-23 17:19 UTC and 2026-12-23 18:22 UTC.

[Full CSV](data/new-packagist-packages-2026-12-23T18-22-17-103252Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-23 17:20:41 | [idempotencykit/postgres](https://www.nuget.org/packages/idempotencykit%2Fpostgres) | v0.1.0-beta.1 |  | PostgreSQL Standard and Transactional idempotency provider for PHP |
| 2026-12-23 17:22:57 | [idempotencykit/mysql](https://www.nuget.org/packages/idempotencykit%2Fmysql) | v0.1.0-beta.1 |  | MySQL and MariaDB Standard and Transactional idempotency provider for PHP |
| 2026-12-23 17:31:55 | [letsdeploy/statamic-basecamp](https://www.nuget.org/packages/letsdeploy%2Fstatamic-basecamp) | v0.1.1 |  |  |
| 2026-12-23 17:38:16 | [veldhost/sdk](https://www.nuget.org/packages/veldhost%2Fsdk) | v0.1.0 | veldhost | Official PHP SDK for veldhost, managed web hosting in the EU: sites, deploys, D… |
| 2026-12-23 17:59:03 | [gouveatech/queues](https://www.nuget.org/packages/gouveatech%2Fqueues) | v0.1.0 | Angelo Gouvea | Reliable asynchronous PHP job queues with tenant isolation and multiple drivers. |
| 2026-12-23 18:01:20 | [rodrigoborges/python-parser](https://www.nuget.org/packages/rodrigoborges%2Fpython-parser) | v0.1.0 |  | Python 3 parser written in PHP: tokens and the same AST as Python's ast module,… |
| 2026-12-23 18:08:10 | [edisonlabs/database_sanitize](https://www.nuget.org/packages/edisonlabs%2Fdatabase_sanitize) | 4.0.0 |  | Provides drush commands for yaml sanitization files checks and generation. |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
