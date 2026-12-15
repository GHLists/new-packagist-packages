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

## Latest list — 2026-12-15 05:20 UTC

New packages created between 2026-12-15 04:21 UTC and 2026-12-15 05:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-15T05-20-12-607849Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-15 04:40:05 | [galvao/laminas-db-companion](https://www.nuget.org/packages/galvao%2Flaminas-db-companion) | 1.0.0-alpha | Er Galvão Abbott | An utilitarian component that reduces code repetition, increases reusability an… |
| 2026-12-15 04:49:36 | [galvao/libzupt-php](https://www.nuget.org/packages/galvao%2Flibzupt-php) | 1.0.0 | Er Galvão Abbott | Usage of libzupt to be able to implement post-quantum resistant cryptography |
| 2026-12-15 04:54:04 | [a-yasui/tus-php](https://www.nuget.org/packages/a-yasui%2Ftus-php) | v2.5.0 | Ankit Pokhrel; a.yasui | A pure PHP server and client for the tus resumable upload protocol v1.0.0, via… |
| 2026-12-15 05:10:53 | [hboot/hboot](https://www.nuget.org/packages/hboot%2Fhboot) | v0.1.0 | Dayu | hboot —— 仿 FastAPI 的 PHP 框架：属性式路由、依赖注入、模型校验、自动生成 OpenAPI 文档 |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
