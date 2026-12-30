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

## Latest list — 2026-12-30 17:20 UTC

New packages created between 2026-12-30 16:20 UTC and 2026-12-30 17:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-30T17-20-03-81229Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-30 16:26:06 | [fallahalireza/laravel-php-jalali](https://www.nuget.org/packages/fallahalireza%2Flaravel-php-jalali) | v0.1.0 | Alireza Fallah | A modern, immutable, spec-driven Jalali (Solar Hijri) date library for Laravel… |
| 2026-12-30 16:27:15 | [aansh/bikram-sambat-laravel](https://www.nuget.org/packages/aansh%2Fbikram-sambat-laravel) | v1.0.0 |  | Bikram Sambat (Nepali) date toolkit for Laravel: immutable AD/BS date objects,… |
| 2026-12-30 16:27:49 | [diepxuan/laravel-catalog](https://www.nuget.org/packages/diepxuan%2Flaravel-catalog) | 4.7.5 | Tran Ngoc Duc | Catalog package for DXPanel |
| 2026-12-30 16:33:57 | [dartsapi/php-sdk](https://www.nuget.org/packages/dartsapi%2Fphp-sdk) | v1.0.0 | Darts API | Official PHP client for the Darts API: darts results since 1994, three-dart ave… |
| 2026-12-30 16:36:47 | [silin/shopware-impact-graph](https://www.nuget.org/packages/silin%2Fshopware-impact-graph) | v0.1.0 |  | See what a Shopware 6 change affects and which tests to run: callers, decorator… |
| 2026-12-30 16:48:32 | [rasuvaeff/ab-testing](https://www.nuget.org/packages/rasuvaeff%2Fab-testing) | v0.1.0 | Victor Razuvaev | Deterministic A/B testing: assignment, targeting, sticky variants, exposure, co… |
| 2026-12-30 16:48:33 | [rasuvaeff/ab-testing-stats](https://www.nuget.org/packages/rasuvaeff%2Fab-testing-stats) | v0.1.0 | Victor Razuvaev | Verdict of an A/B test from aggregated numbers: sample ratio check, sequential… |
| 2026-12-30 16:53:10 | [rasuvaeff/ab-testing-web](https://www.nuget.org/packages/rasuvaeff%2Fab-testing-web) | v0.1.0 | Victor Razuvaev | PSR-15 side of the A/B testing family: subject cookie, sticky variants, signed… |
| 2026-12-30 16:53:12 | [rasuvaeff/ab-testing-outbox](https://www.nuget.org/packages/rasuvaeff%2Fab-testing-outbox) | v0.1.0 | Victor Razuvaev | Events of the A/B testing family through a transactional outbox: exposures, con… |
| 2026-12-30 16:53:20 | [rasuvaeff/ab-testing-clickhouse](https://www.nuget.org/packages/rasuvaeff%2Fab-testing-clickhouse) | v0.1.0 | Victor Razuvaev | ClickHouse side of the A/B testing family: tables for exposures, conversions an… |
| 2026-12-30 16:54:27 | [arup/sbi-nextgen-eis](https://www.nuget.org/packages/arup%2Fsbi-nextgen-eis) | v1.0.0 |  | SBI NextGen EIS Laravel Package |
| 2026-12-30 16:55:29 | [flintglade/background-removal-client](https://www.nuget.org/packages/flintglade%2Fbackground-removal-client) | v1.0.0 | Mark Townsend; Flintglade | Keeps code written for mtownsend/remove-bg working after December 1, 2026. Same… |
| 2026-12-30 17:03:00 | [calebdw/mago-laravel](https://www.nuget.org/packages/calebdw%2Fmago-laravel) | v0.1.1 | Caleb White | A Mago extension for analysis of Laravel applications and packages. |
| 2026-12-30 17:05:58 | [socket-manager/webtransport-project](https://www.nuget.org/packages/socket-manager%2Fwebtransport-project) | v1.0.0 | lib.tech.engineer | WebTransport（QUIC / HTTP/3）サーバー開発環境 |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
