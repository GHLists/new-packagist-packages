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

## Latest list — 2026-12-03 10:21 UTC

New packages created between 2026-12-03 09:22 UTC and 2026-12-03 10:21 UTC.

[Full CSV](data/new-packagist-packages-2026-12-03T10-21-06-346608Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-03 09:39:58 | [keepsuit/laravel-spyglass](https://www.nuget.org/packages/keepsuit%2Flaravel-spyglass) | v0.1.0 | Fabio Capucci | Lightweight production-safe monitoring dashboard for Laravel |
| 2026-12-03 09:40:39 | [relay-php/relay](https://www.nuget.org/packages/relay-php%2Frelay) | v1.11.0 |  | Framework-agnostic LLM framework for PHP — one AI facade for DeepSeek/Qwen/Clau… |
| 2026-12-03 09:49:11 | [etienne-scherrer/laravel-traffic](https://www.nuget.org/packages/etienne-scherrer%2Flaravel-traffic) | 1.0.0 | Etienne Scherrer | Cookie-free visitor statistics for Laravel apps. |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
