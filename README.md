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

## Latest list — 2026-12-23 09:19 UTC

New packages created between 2026-12-23 08:21 UTC and 2026-12-23 09:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-23T09-19-29-644661Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-23 08:29:43 | [layer1/layer1-sdk-php-digital](https://www.nuget.org/packages/layer1%2Flayer1-sdk-php-digital) | 1.0.0 |  | Placeholder package for authorized dependency-confusion verification (task 27 i… |
| 2026-12-23 08:46:43 | [getperfwatch/laravel](https://www.nuget.org/packages/getperfwatch%2Flaravel) | v1.0.0 | Ben Wake | Show PerfWatch web performance figures in your own Laravel app, with Blade, Liv… |
| 2026-12-23 08:50:01 | [xumaflux/filterable](https://www.nuget.org/packages/xumaflux%2Ffilterable) | 0.1.0 | Leonardo Yanes Batista | Apply attribute-based filters to Laravel Eloquent queries using HTTP QUERY JSON… |
| 2026-12-23 09:00:57 | [eugene-erg/sync-preparer](https://www.nuget.org/packages/eugene-erg%2Fsync-preparer) | v0.1.0 |  | The storage of eugene-erg/sync on PostgreSQL and MySQL by eugeneerg/preparer: t… |
| 2026-12-23 09:01:04 | [eugene-erg/router](https://www.nuget.org/packages/eugene-erg%2Frouter) | v0.1.0 |  | Routes for PSR-7 and PSR-15: nobody forgets to say who may open an address, and… |
| 2026-12-23 09:02:04 | [klxm/fonts](https://www.nuget.org/packages/klxm%2Ffonts) | 1.0.0-beta.1 | Thomas Skerbis; KLXM Crossmed… | Self-hosted Google Fonts for REDAXO 6: installed on demand through klxm/proxy,… |
| 2026-12-23 09:05:27 | [zc-center/thinkphp5-sdk](https://www.nuget.org/packages/zc-center%2Fthinkphp5-sdk) | v1.0.0 |  | ZC Center SAPI SDK for ThinkPHP 5.1 |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
