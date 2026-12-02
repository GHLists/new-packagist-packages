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

## Latest list — 2026-12-02 18:19 UTC

New packages created between 2026-12-02 17:20 UTC and 2026-12-02 18:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-02T18-19-12-141779Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-02 17:31:48 | [wp-fail2ban/wp-fail2ban-cli](https://www.nuget.org/packages/wp-fail2ban%2Fwp-fail2ban-cli) | v1.0.0 | Charles Lecklider | WP-CLI commands for configuring, managing, and monitoring WP fail2ban and its a… |
| 2026-12-02 17:37:06 | [initearth/think-enum](https://www.nuget.org/packages/initearth%2Fthink-enum) | v4.0.0 | initearth | PHP 枚举增强工具，内置 ThinkPHP 8 语言包适配器 |
| 2026-12-02 17:47:12 | [stougeiro/support](https://www.nuget.org/packages/stougeiro%2Fsupport) | v0.1.0 | stougeiro | Lightweight, dependency-free PHP 8.3+ static helpers for arrays, strings, dates… |
| 2026-12-02 17:55:18 | [nocustpay/nocustpay-php](https://www.nuget.org/packages/nocustpay%2Fnocustpay-php) | v1.0.0 |  | PHP SDK for the NoCustPay crypto payment API. |
| 2026-12-02 18:11:56 | [engineertechlabs/dbadmin](https://www.nuget.org/packages/engineertechlabs%2Fdbadmin) | v1.0.0 |  | Unified phpMyAdmin-inspired database administration platform for PostgreSQL and… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
