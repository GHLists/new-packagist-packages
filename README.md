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

## Latest list — 2026-12-01 10:22 UTC

New packages created between 2026-12-01 09:21 UTC and 2026-12-01 10:22 UTC.

[Full CSV](data/new-packagist-packages-2026-12-01T10-22-03-498592Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-01 09:26:15 | [helsingborg-stad/wpmu-disable-media-delete](https://www.nuget.org/packages/helsingborg-stad%2Fwpmu-disable-media-delete) | 0.2.3 | Thor Brink @ Helsingborg Stad | Disable media delete by config. Typically useful in staging environments using… |
| 2026-12-01 09:34:14 | [ibrcan/dijital-vergi](https://www.nuget.org/packages/ibrcan%2Fdijital-vergi) | v0.1.0 |  | GİB Dijital Vergi Dairesi (dijital.gib.gov.tr) için modern PHP 8.4+ SDK — iki a… |
| 2026-12-01 09:38:09 | [reikem/mail-client](https://www.nuget.org/packages/reikem%2Fmail-client) | v1.0.1 | Reikem IT Systemhaus GmbH | PHP client for the RKMail email API: send single, list and personalized batch m… |
| 2026-12-01 09:50:20 | [nubos/starterkit](https://www.nuget.org/packages/nubos%2Fstarterkit) | v1.64.0 |  | A Laravel starter kit for multi-tenant business applications. Start with teams,… |
| 2026-12-01 09:50:56 | [relay-php/relay](https://www.nuget.org/packages/relay-php%2Frelay) | v1.3.0 |  | Framework-agnostic, production-ready LLM gateway client for PHP — Chinese provi… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
