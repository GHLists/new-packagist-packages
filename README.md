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

## Latest list — 2026-12-08 21:22 UTC

New packages created between 2026-12-08 20:19 UTC and 2026-12-08 21:22 UTC.

[Full CSV](data/new-packagist-packages-2026-12-08T21-22-42-014306Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-08 20:22:58 | [componenta/gd-image-processor](https://www.nuget.org/packages/componenta%2Fgd-image-processor) | v1.0.0 |  | GD implementation of the Componenta image processing contract |
| 2026-12-08 20:22:58 | [componenta/image-processing](https://www.nuget.org/packages/componenta%2Fimage-processing) | v1.0.0 |  | Engine-independent static raster image processing contracts for Componenta |
| 2026-12-08 20:36:34 | [advanced-web-tools/framework](https://www.nuget.org/packages/advanced-web-tools%2Fframework) | 27.2.1 |  | Advanced Web Tools, a PHP framework for extensible web applications. |
| 2026-12-08 20:39:44 | [survos/openverse-bundle](https://www.nuget.org/packages/survos%2Fopenverse-bundle) | 2.47.11 |  | Symfony integration for the Openverse media discovery client |
| 2026-12-08 20:39:46 | [survos/openverse-client](https://www.nuget.org/packages/survos%2Fopenverse-client) | 2.47.11 |  | Typed client for Openverse image and audio discovery |
| 2026-12-08 20:46:09 | [initearth/think-tree](https://www.nuget.org/packages/initearth%2Fthink-tree) | v1.0.0 |  | 通用的树型结构生成类，支持无限级分类、树形下拉框、UL 菜单、树形数组等。 |
| 2026-12-08 21:08:57 | [mlaroy/statamic-converse](https://www.nuget.org/packages/mlaroy%2Fstatamic-converse) | v0.1.0 | Michael LaRoy | Laravel Converse for Statamic: a control panel chat, a safety layer for write t… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
