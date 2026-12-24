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

## Latest list — 2026-12-24 11:19 UTC

New packages created between 2026-12-24 10:20 UTC and 2026-12-24 11:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-24T11-19-57-473355Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-24 10:39:37 | [rasuvaeff/outbox](https://www.nuget.org/packages/rasuvaeff%2Foutbox) | v0.1.0 | Victor Razuvaev | Transactional outbox pattern: framework-agnostic core with claiming, retries an… |
| 2026-12-24 10:39:40 | [rasuvaeff/webhooks](https://www.nuget.org/packages/rasuvaeff%2Fwebhooks) | v0.1.0 | Victor Razuvaev | HMAC-signed webhook infrastructure — outbound signing, inbound verification, re… |
| 2026-12-24 10:53:28 | [rasuvaeff/outbox-testing](https://www.nuget.org/packages/rasuvaeff%2Foutbox-testing) | v0.1.0 | Victor Razuvaev | Framework-agnostic contract checks for rasuvaeff/outbox storages |
| 2026-12-24 10:55:07 | [suppo/suppo-php](https://www.nuget.org/packages/suppo%2Fsuppo-php) | v0.1.0 |  | Answer Suppo tool calls, register tools, and sign widget identity tokens from P… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
