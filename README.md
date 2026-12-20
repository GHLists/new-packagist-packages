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

## Latest list — 2026-12-20 10:19 UTC

New packages created between 2026-12-20 09:19 UTC and 2026-12-20 10:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-20T10-19-03-69867Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-20 09:23:13 | [dskripchenko/php-excel](https://www.nuget.org/packages/dskripchenko%2Fphp-excel) | v1.0.0 | Denis Skripchenko | Excel in PHP without the memory bill: stream .xlsx files of any size with style… |
| 2026-12-20 09:24:47 | [dskripchenko/laravel-php-excel](https://www.nuget.org/packages/dskripchenko%2Flaravel-php-excel) | v1.0.0 | Denis Skripchenko | Laravel adapter for dskripchenko/php-excel: stream exports to downloads, disks… |
| 2026-12-20 09:26:40 | [iconify-set/fmicon](https://www.nuget.org/packages/iconify-set%2Ffmicon) | 2.2.572 |  | FM Icons from Iconify: a PHP enum of every icon name, plus the set's Iconify JS… |
| 2026-12-20 09:26:51 | [iconify-set/fmicon-color](https://www.nuget.org/packages/iconify-set%2Ffmicon-color) | 2.2.572 |  | FM Icons Color from Iconify: a PHP enum of every icon name, plus the set's Icon… |
| 2026-12-20 09:27:07 | [iconify-set/qingicon](https://www.nuget.org/packages/iconify-set%2Fqingicon) | 2.2.572 |  | QingIcon from Iconify: a PHP enum of every icon name, plus the set's Iconify JS… |
| 2026-12-20 09:27:23 | [iconify-set/siunta](https://www.nuget.org/packages/iconify-set%2Fsiunta) | 2.2.572 |  | Siunta Icons from Iconify: a PHP enum of every icon name, plus the set's Iconif… |
| 2026-12-20 09:43:00 | [zhangzhangzui/yii2-sms](https://www.nuget.org/packages/zhangzhangzui%2Fyii2-sms) | v2.2.3 | 张张嘴 | Yii2 多渠道短信组件 — 场景化模板映射 + 跨厂商故障转移 + 回调状态追踪 |
| 2026-12-20 10:14:44 | [zhangzhangzui/yii2-storage](https://www.nuget.org/packages/zhangzhangzui%2Fyii2-storage) | v1.1.0 | zhangzhangzui | Yii2.0 框架的统一文件上传存储组件，支持多种存储驱动，提供安全扫描、文件去重、两阶段上传等企业级能力。 |
| 2026-12-20 10:17:03 | [adachsoft/workflow-worker-contracts](https://www.nuget.org/packages/adachsoft%2Fworkflow-worker-contracts) | v0.1.0 | Arkadiusz Adach | Framework-independent contracts and value types for workflow workers and worker… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
