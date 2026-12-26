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

## Latest list — 2026-12-26 04:20 UTC

New packages created between 2026-12-26 03:22 UTC and 2026-12-26 04:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-26T04-20-13-72393Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-26 03:28:22 | [ablihub/ablihub](https://www.nuget.org/packages/ablihub%2Fablihub) | v0.1.0 | AbliHub Engineering | Official PHP SDK for AbliHub (abli-1) — Anonymous Uncensored & Weight-Level Abl… |
| 2026-12-26 03:32:44 | [tryhackx/flarum-cover-studio](https://www.nuget.org/packages/tryhackx%2Fflarum-cover-studio) | v2.4.0 | TryHackX | Profile covers with a position and zoom that anyone can set, kept in the FoF Up… |
| 2026-12-26 03:49:28 | [lcoy/directory-bot](https://www.nuget.org/packages/lcoy%2Fdirectory-bot) | v1.0.0 | Lcoy | 目录机器人：读取指定标签下全部讨论标题，按首字母排序生成带链接的 Markdown 目录帖，并在内容或标签变化时自动更新。 |
| 2026-12-26 04:01:31 | [php-io-extensions/box3d](https://www.nuget.org/packages/php-io-extensions%2Fbox3d) | v0.12.0 | Project Saturn Studios, LLC | 1:1 PHP bindings of Box3D main (0.2.0), with the library compiled into the exte… |
| 2026-12-26 04:02:44 | [lcoy/bot-platform](https://www.nuget.org/packages/lcoy%2Fbot-platform) | v1.0.0 | Lcoy | 通用机器人平台框架：以原生 Flarum 账号运行可插拔的自动化任务（cron 与事件驱动，队列执行）。 |
| 2026-12-26 04:11:49 | [tryhackx/flarum-thumb-sliders](https://www.nuget.org/packages/tryhackx%2Fflarum-thumb-sliders) | v2.3.0 | TryHackX | Thumbnails of topics in the Flarum discussion list: a slider of the images from… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
