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

## Latest list — 2026-12-19 07:21 UTC

New packages created between 2026-12-19 06:20 UTC and 2026-12-19 07:21 UTC.

[Full CSV](data/new-packagist-packages-2026-12-19T07-21-11-39548Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-19 06:24:05 | [eol-network/librenms-lifecycle](https://www.nuget.org/packages/eol-network%2Flibrenms-lifecycle) | v0.1.0 | eol.network | LibreNMS plugin: end of sale, end of support and CISA KEV exposure for every de… |
| 2026-12-19 06:28:12 | [unwahas/error-managements](https://www.nuget.org/packages/unwahas%2Ferror-managements) | v1.0.6 | Brian | Error logging and protected error-log API for Laravel applications |
| 2026-12-19 06:42:49 | [sirius/utils](https://www.nuget.org/packages/sirius%2Futils) | v2.0.0 | Sirius: Code; Fathul Husnan | Immutable data helpers for Laravel applications. |
| 2026-12-19 06:52:57 | [mailtd/mailtd](https://www.nuget.org/packages/mailtd%2Fmailtd) | v3.0.0 |  | PHP client for Mail.td mailboxes and private email testing |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
