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

## Latest list — 2026-12-04 02:20 UTC

New packages created between 2026-12-04 01:30 UTC and 2026-12-04 02:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-04T02-20-55-079343Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-04 01:33:56 | [susantokun/lir-starter](https://www.nuget.org/packages/susantokun%2Flir-starter) | v1.0.0 |  | Starter kit Laravel yang dipasang oleh lir-kit: Inertia, React, shadcn (Base UI… |
| 2026-12-04 01:43:04 | [initearth/think-enums](https://www.nuget.org/packages/initearth%2Fthink-enums) | v1.0.0 | initearth | PHP 枚举增强工具，内置 ThinkPHP 8 多语言适配 |
| 2026-12-04 01:56:55 | [uams-web/aether-passcal](https://www.nuget.org/packages/uams-web%2Faether-passcal) | v0.1.0 | UAMS Web Services; Josh Daugh… | PassCal events on UAMS Statamic sites through a server-rendered tag. |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
