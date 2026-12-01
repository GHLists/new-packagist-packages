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

## Latest list — 2026-12-01 17:22 UTC

New packages created between 2026-12-01 16:21 UTC and 2026-12-01 17:22 UTC.

[Full CSV](data/new-packagist-packages-2026-12-01T17-22-05-21468Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-01 16:23:41 | [inilim/windows-dir-finder](https://www.nuget.org/packages/inilim%2Fwindows-dir-finder) | 0.0.20261201 | inilim; Web community |  |
| 2026-12-01 16:30:27 | [initearth/think-enum](https://www.nuget.org/packages/initearth%2Fthink-enum) | v2.0.0 | initearth | PHP 枚举增强工具，内置 ThinkPHP 8 语言包适配器 |
| 2026-12-01 16:33:13 | [ctlogs/ctlogs](https://www.nuget.org/packages/ctlogs%2Fctlogs) | v0.1.0 | Apps34 | PHP client for the ctlogs.dev Certificate Transparency API: search TLS certific… |
| 2026-12-01 16:50:25 | [nubos/starterkit](https://www.nuget.org/packages/nubos%2Fstarterkit) | v1.67.0 |  | A Laravel starter kit for multi-tenant business applications. Start with teams,… |
| 2026-12-01 16:53:18 | [datacircle/laravel](https://www.nuget.org/packages/datacircle%2Flaravel) | v0.1.0 | Wayne Hamadi | Find the best GTM APIs. A Laravel client, facade and artisan commands for Datac… |
| 2026-12-01 16:59:53 | [notonza/php-enumex](https://www.nuget.org/packages/notonza%2Fphp-enumex) | v1.0.0 | Kangin Kim | Native enum extensions, reusable enum traits, and class-based enums for PHP >=… |
| 2026-12-01 17:10:51 | [initearth/think-response](https://www.nuget.org/packages/initearth%2Fthink-response) | v2.0.0 | initearth; AI | 为 ThinkPHP 8 API 项目提供规范统一的响应数据结构 |
| 2026-12-01 17:12:58 | [spline/image](https://www.nuget.org/packages/spline%2Fimage) | v0.1.0 | Maarten Thiebou | Image processing for PHP: dimensions and EXIF, resizing and cropping with GD, I… |
| 2026-12-01 17:14:10 | [datacircle/datacircle-bundle](https://www.nuget.org/packages/datacircle%2Fdatacircle-bundle) | v0.1.0 | Wayne Hamadi | Find the best GTM APIs. A Symfony bundle with a client and console commands for… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
