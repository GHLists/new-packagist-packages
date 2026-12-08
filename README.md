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

## Latest list — 2026-12-08 03:20 UTC

New packages created between 2026-12-08 02:19 UTC and 2026-12-08 03:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-08T03-20-18-693428Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-08 02:44:16 | [impulsewatch/impulsewatch-php](https://www.nuget.org/packages/impulsewatch%2Fimpulsewatch-php) | v1.0.0 | Practical Objects, LLC dba Im… | Official zero-dependency PHP 8.1+ SDK for ImpulseWatch uptime monitoring, cron… |
| 2026-12-08 02:50:56 | [relay-php/relay](https://www.nuget.org/packages/relay-php%2Frelay) | v1.27.0 |  | Framework-agnostic LLM framework for PHP — one AI facade for DeepSeek/Qwen/Clau… |
| 2026-12-08 02:54:31 | [tojike/workerman-kcp](https://www.nuget.org/packages/tojike%2Fworkerman-kcp) | v1.0.0 | tojike | Pure PHP resident-memory KCP networking framework for Workerman with Reed-Solom… |
| 2026-12-08 03:10:28 | [ernestdefoe/teaser](https://www.nuget.org/packages/ernestdefoe%2Fteaser) | 1.0.0 | Ernest Defoe; Link Robins | Premium discussions show non-premium users the opening lines of the first post… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
