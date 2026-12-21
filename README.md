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

## Latest list — 2026-12-21 12:20 UTC

New packages created between 2026-12-21 11:21 UTC and 2026-12-21 12:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-21T12-20-17-387916Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-21 11:43:02 | [ezai/laravel](https://www.nuget.org/packages/ezai%2Flaravel) | v0.1.0 |  | EZ AI support desk for Laravel platforms: start support chats for your signed-i… |
| 2026-12-21 11:43:36 | [rhosono/dart-sass-compiler](https://www.nuget.org/packages/rhosono%2Fdart-sass-compiler) | 1.0.0 | Ryusei Hosono | Decorates Shopware's ScssPhpCompiler with a standalone native Dart Sass binary… |
| 2026-12-21 11:43:37 | [rhosono/parallel-theme-compile](https://www.nuget.org/packages/rhosono%2Fparallel-theme-compile) | 1.0.0 | Ryusei Hosono | Decorates Shopware's theme:compile command with --parallel and --workers to com… |
| 2026-12-21 11:50:56 | [qorkv/qorkv-php](https://www.nuget.org/packages/qorkv%2Fqorkv-php) | v1.7.1 | QorKV Contributors | Zero-dependency PHP 8.3+ client & framework adapters (Raw PHP, Laravel, Symfony… |
| 2026-12-21 11:51:57 | [slpxxv/cosmos-framework](https://www.nuget.org/packages/slpxxv%2Fcosmos-framework) | v0.1.0 |  | Cosmos core: module system, themes, JSON layouts, admin area, settings, users a… |
| 2026-12-21 11:52:37 | [slpxxv/cosmos](https://www.nuget.org/packages/slpxxv%2Fcosmos) | v0.1.0 |  | Skeleton of a Cosmos application: modular Laravel with themes, JSON layouts and… |
| 2026-12-21 12:08:27 | [toolcms/toolcms-project](https://www.nuget.org/packages/toolcms%2Ftoolcms-project) | v1.0.0 | Jason | TOOLCMS 内容管理系统初始工程骨架（基于 webman） |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
