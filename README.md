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

## Latest list — 2026-12-08 10:19 UTC

New packages created between 2026-12-08 09:21 UTC and 2026-12-08 10:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-08T10-19-02-907575Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-08 09:22:49 | [suawave/module-payment](https://www.nuget.org/packages/suawave%2Fmodule-payment) | 1.0.0 |  | Accept stablecoin payments such as USDT in Magento 2. An order is paid only aft… |
| 2026-12-08 09:34:46 | [nubos/starterkit](https://www.nuget.org/packages/nubos%2Fstarterkit) | v1.87.0 |  | A Laravel starter kit for multi-tenant business applications. Start with teams,… |
| 2026-12-08 09:36:02 | [enabel/monitoring-bundle](https://www.nuget.org/packages/enabel%2Fmonitoring-bundle) | v0.1.0 | Damien LAGAE | Errors, traces, logs and cron check-ins of Enabel Symfony applications sent to… |
| 2026-12-08 09:51:55 | [muqsit/fakeplayer](https://www.nuget.org/packages/muqsit%2Ffakeplayer) | 1.0.0 |  | Fake players for testing and debugging PocketMine-MP plugins. |
| 2026-12-08 09:58:33 | [marciopaiva/infinispan-stubs](https://www.nuget.org/packages/marciopaiva%2Finfinispan-stubs) | 0.5.4 |  | Stubs of the infinispan PHP extension, for IDEs and static analysis. |
| 2026-12-08 09:59:39 | [reskyu/laravel-gdrive-db-backup](https://www.nuget.org/packages/reskyu%2Flaravel-gdrive-db-backup) | v1.0.0 | reskyu | Automated, zero-dependency MySQL/MariaDB database backups streamed directly to… |
| 2026-12-08 10:01:15 | [disify/disify-php](https://www.nuget.org/packages/disify%2Fdisify-php) | v1.1.0 | Disify | Official Disify SDK - Disposable email detection API |
| 2026-12-08 10:01:18 | [mybeast/analytics-laravel](https://www.nuget.org/packages/mybeast%2Fanalytics-laravel) | v0.1.0 | My Beast | Laravel SDK for My Beast Analytics (services.my-beast.com/analytics): counts yo… |
| 2026-12-08 10:05:16 | [konradmichalik/outbound-bundle](https://www.nuget.org/packages/konradmichalik%2Foutbound-bundle) | 0.1.1 | Konrad Michalik | Symfony bundle for php-outbound: typed API interfaces as autowired services |
| 2026-12-08 10:05:16 | [konradmichalik/symfony-outbound-bundle](https://www.nuget.org/packages/konradmichalik%2Fsymfony-outbound-bundle) | 0.1.1 | Konrad Michalik | Symfony bundle for php-outbound: typed API interfaces as autowired services |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
