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

## Latest list — 2026-12-31 07:20 UTC

New packages created between 2026-12-31 06:21 UTC and 2026-12-31 07:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-31T07-20-00-878959Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-31 06:23:21 | [errortracker/php](https://www.nuget.org/packages/errortracker%2Fphp) | v1.0.0 | CyberKrux | Send PHP errors to errortracker. Free error tracking with plain-English explana… |
| 2026-12-31 06:31:04 | [priyank57/laravel-worth-it](https://www.nuget.org/packages/priyank57%2Flaravel-worth-it) | v0.1.0 | Priyank | Find out, route by route, whether Rust, Go or Octane would really make your Lar… |
| 2026-12-31 06:39:23 | [linjuchen/ip2region](https://www.nuget.org/packages/linjuchen%2Fip2region) | 1.1.0 | linjuchen | PHP C extension for zoujingli/ip2region XDB v3 IPv4/IPv6 geolocation lookup |
| 2026-12-31 06:44:17 | [contentufo/contentufo-laravel](https://www.nuget.org/packages/contentufo%2Fcontentufo-laravel) | v1.0.0 | ContentUFO | Standardized, secure endpoint for Laravel sites to receive blog articles from C… |
| 2026-12-31 07:10:08 | [linjuchen/biyuanbo](https://www.nuget.org/packages/linjuchen%2Fbiyuanbo) | 1.4.0 | linjuchen | PHP C extension for Chinese ID card and vehicle plate validation, lunar calenda… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
