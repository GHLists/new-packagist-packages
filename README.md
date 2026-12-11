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

## Latest list — 2026-12-11 23:19 UTC

New packages created between 2026-12-11 22:20 UTC and 2026-12-11 23:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-11T23-19-52-00473Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-11 22:25:51 | [wkprojects/web-core](https://www.nuget.org/packages/wkprojects%2Fweb-core) | v1.0.0 |  | Shared web infrastructure for wkprojects PHP applications |
| 2026-12-11 22:30:44 | [nubos/starterkit](https://www.nuget.org/packages/nubos%2Fstarterkit) | v1.90.0 |  | A Laravel starter kit for multi-tenant business applications. Start with teams,… |
| 2026-12-11 22:57:43 | [raneomik/nette-realtime-contracts](https://www.nuget.org/packages/raneomik%2Fnette-realtime-contracts) | v0.1.0 |  | Contracts shared by raneomik/nette-mercure and raneomik/nette-pwa: topic author… |
| 2026-12-11 23:10:04 | [anectico/sdk](https://www.nuget.org/packages/anectico%2Fsdk) | v1.0.0 | Anectico | Person-centric analytics, feature flags and OpenTelemetry for PHP servers |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
