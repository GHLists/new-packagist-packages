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

## Latest list — 2026-11-30 07:19 UTC

New packages created between 2026-11-30 06:20 UTC and 2026-11-30 07:19 UTC.

[Full CSV](data/new-packagist-packages-2026-11-30T07-19-10-903744Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-11-30 06:24:09 | [shadpay/sdk](https://www.nuget.org/packages/shadpay%2Fsdk) | v1.2.0 |  | Official PHP client library for the ShadPay merchant API (/v1). All amounts are… |
| 2026-11-30 06:43:27 | [szgyds/gy-cron](https://www.nuget.org/packages/szgyds%2Fgy-cron) | v1.1.2 | szgyds | Hyperf 2.2 / 3.1 / 3.2 跨版本分布式定时任务组件：Scheduler 主动调度，Worker 注解声明任务，JSON-RPC 同步执行。 |
| 2026-11-30 06:51:38 | [denetorus/galaxy-db-migration](https://www.nuget.org/packages/denetorus%2Fgalaxy-db-migration) | v0.1.0 |  | Database schema validation and structured migration planning. |
| 2026-11-30 07:06:42 | [jhemmmm/laravel-worker-mail-relay](https://www.nuget.org/packages/jhemmmm%2Flaravel-worker-mail-relay) | v1.0.0 |  | Send Laravel mail through any SMTP provider from a Cloudflare Worker. |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
