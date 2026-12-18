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

## Latest list — 2026-12-18 03:22 UTC

New packages created between 2026-12-18 02:20 UTC and 2026-12-18 03:22 UTC.

[Full CSV](data/new-packagist-packages-2026-12-18T03-22-12-879164Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-18 02:55:42 | [monkeyscloud/monkeyslegion-starter-api](https://www.nuget.org/packages/monkeyscloud%2Fmonkeyslegion-starter-api) | 2.2.0 | MonKeysCloud Team | MonkeysLegion API application starter |
| 2026-12-18 02:55:49 | [monkeyscloud/monkeyslegion-starter-inertia](https://www.nuget.org/packages/monkeyscloud%2Fmonkeyslegion-starter-inertia) | 2.2.0 | MonKeysCloud Team | MonkeysLegion Inertia application starter |
| 2026-12-18 02:55:56 | [monkeyscloud/monkeyslegion-starter-live](https://www.nuget.org/packages/monkeyscloud%2Fmonkeyslegion-starter-live) | 2.2.0 | MonKeysCloud Team | MonkeysLegion Live application starter |
| 2026-12-18 03:11:37 | [arout/rhapsody-security](https://www.nuget.org/packages/arout%2Frhapsody-security) | v1.0.0 |  | Security analyzer for Rhapsody apps: static checks (SQL injection, XSS, CSRF, m… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
