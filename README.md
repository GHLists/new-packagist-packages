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

## Latest list — 2026-12-14 20:22 UTC

New packages created between 2026-12-14 19:19 UTC and 2026-12-14 20:22 UTC.

[Full CSV](data/new-packagist-packages-2026-12-14T20-22-04-90587Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-14 19:22:31 | [usenadia/usenadia-php](https://www.nuget.org/packages/usenadia%2Fusenadia-php) | v0.1.0 | UseNadia | PHP SDK for the UseNadia public API: schedule posts, manage channels and worksp… |
| 2026-12-14 19:22:55 | [nubos/starterkit](https://www.nuget.org/packages/nubos%2Fstarterkit) | v1.93.0 |  | A Laravel starter kit for multi-tenant business applications. Start with teams,… |
| 2026-12-14 19:27:56 | [se7enxweb/exp_proxy_purge](https://www.nuget.org/packages/se7enxweb%2Fexp_proxy_purge) | 1.0.0 | 7x | Exponential Proxy Purge: when content changes, purge the pages that show it fro… |
| 2026-12-14 19:28:37 | [actuallytracking/laravel](https://www.nuget.org/packages/actuallytracking%2Flaravel) | v1.0.0 | Actually Tracking | Send events, profiles, revenue and groups from your Laravel app to Actually Tra… |
| 2026-12-14 19:35:43 | [cpt-treeds/seat-indy](https://www.nuget.org/packages/cpt-treeds%2Fseat-indy) | 0.0.1 |  | Industry planning and material calculator for EVE Online SEAT |
| 2026-12-14 20:03:03 | [metsoft/magento2-bot-challenge](https://www.nuget.org/packages/metsoft%2Fmagento2-bot-challenge) | v0.1.1 | Joe Metcalfe | N/A |
| 2026-12-14 20:08:39 | [n1ce2k/nexor-account](https://www.nuget.org/packages/n1ce2k%2Fnexor-account) | v0.1.0 | n1ce | Модуль «Личный кабинет» для NEXOR CMS: регистрация и вход на сайте, профиль, за… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
