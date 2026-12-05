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

## Latest list — 2026-12-05 20:19 UTC

New packages created between 2026-12-05 19:20 UTC and 2026-12-05 20:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-05T20-19-37-566882Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-05 19:28:15 | [studeo/identity](https://www.nuget.org/packages/studeo%2Fidentity) | v0.1.0 |  | Headless authentication, roles and profiles for Laravel, built on Fortify and P… |
| 2026-12-05 19:32:44 | [pinga-api/pinga-php](https://www.nuget.org/packages/pinga-api%2Fpinga-php) | v0.0.0 | Pinga | SDK PHP oficial do Pinga — API de email transacional (pinga.api.br). Em desenvo… |
| 2026-12-05 20:01:16 | [nubos/starterkit](https://www.nuget.org/packages/nubos%2Fstarterkit) | v1.77.0 |  | A Laravel starter kit for multi-tenant business applications. Start with teams,… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
