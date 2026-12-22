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

## Latest list — 2026-12-22 08:23 UTC

New packages created between 2026-12-22 07:22 UTC and 2026-12-22 08:23 UTC.

[Full CSV](data/new-packagist-packages-2026-12-22T08-23-16-671737Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-22 08:01:13 | [inova/nova-rewrite](https://www.nuget.org/packages/inova%2Fnova-rewrite) | v1.0.0 |  | 多站点复用的通用内容改写内核：规则基座、确定性门禁、AI 网关客户端、HTML 组装与后台设置（Laravel 12 + Filament 5）。 |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
