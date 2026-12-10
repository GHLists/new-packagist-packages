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

## Latest list — 2026-12-10 01:22 UTC

New packages created between 2026-12-10 00:19 UTC and 2026-12-10 01:22 UTC.

[Full CSV](data/new-packagist-packages-2026-12-10T01-22-14-695121Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-10 00:45:56 | [refinephp/laravel-ai-sandbox](https://www.nuget.org/packages/refinephp%2Flaravel-ai-sandbox) | v0.1.0 | RefinePHP | A sandboxed bash tool and a persistent per-conversation workspace for Laravel A… |
| 2026-12-10 00:54:23 | [postsyncer/postsyncer-php](https://www.nuget.org/packages/postsyncer%2Fpostsyncer-php) | v1.0.0 |  | Official PHP SDK for the PostSyncer Unified Social Media API (14 networks, head… |
| 2026-12-10 01:02:05 | [jackfinal/env-manager](https://www.nuget.org/packages/jackfinal%2Fenv-manager) | 2.0 | jxlwqq | Env Manager for Laravel-admin |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
