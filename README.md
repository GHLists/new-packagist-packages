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

## Latest list — 2026-12-25 06:21 UTC

New packages created between 2026-12-25 05:21 UTC and 2026-12-25 06:21 UTC.

[Full CSV](data/new-packagist-packages-2026-12-25T06-21-57-848336Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-25 05:28:57 | [agashe/stringer](https://www.nuget.org/packages/agashe%2Fstringer) | 0.1.0 | Mohamed Yousef | A PHP string manipulation library |
| 2026-12-25 05:41:08 | [eugene-erg/jobs](https://www.nuget.org/packages/eugene-erg%2Fjobs) | v0.1.0 |  | Background jobs kept beside your data: written in the same transaction, repeate… |
| 2026-12-25 05:46:34 | [rasuvaeff/idempotency-testing](https://www.nuget.org/packages/rasuvaeff%2Fidempotency-testing) | v0.1.0 | Victor Razuvaev | Framework-agnostic contract checks for rasuvaeff/idempotency storages |
| 2026-12-25 05:53:38 | [rasuvaeff/idempotency-pdo](https://www.nuget.org/packages/rasuvaeff%2Fidempotency-pdo) | v0.1.0 | Victor Razuvaev | PDO storage for rasuvaeff/idempotency: SQLite, MySQL, MariaDB and PostgreSQL wi… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
