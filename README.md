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

## Latest list — 2026-12-14 15:20 UTC

New packages created between 2026-12-14 14:21 UTC and 2026-12-14 15:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-14T15-20-40-621453Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-14 14:37:07 | [copytop/typo3-crypto-widgets](https://www.nuget.org/packages/copytop%2Ftypo3-crypto-widgets) | v0.1.0 | copy.top | Live crypto widgets from copy.top for TYPO3: the coins top traders are buying,… |
| 2026-12-14 14:42:27 | [alexandrebulete/ddd-site-bundle](https://www.nuget.org/packages/alexandrebulete%2Fddd-site-bundle) | 1.1.0 | Alexandre Bulete | What a site says about itself (name, tagline, logo, declared fields, texts arou… |
| 2026-12-14 14:56:13 | [sergeyapavlov/php-fork-join](https://www.nuget.org/packages/sergeyapavlov%2Fphp-fork-join) | v0.1.0 | SergeyAPavlov | Synchronous fork-join for PHP: every task is a separate fork with its own resul… |
| 2026-12-14 15:01:48 | [ekumanov/flarum-ext-menu-dot](https://www.nuget.org/packages/ekumanov%2Fflarum-ext-menu-dot) | v1.0.0 | ekumanov | Makes the dot on the mobile menu button trustworthy: unread notifications, open… |
| 2026-12-14 15:05:50 | [rasuvaeff/hongbao](https://www.nuget.org/packages/rasuvaeff%2Fhongbao) | v1.0.0 | Victor Razuvaev | WeChat-style red envelope (hongbao, lucky money) splitter with an exact-sum gua… |
| 2026-12-14 15:08:23 | [ekumanov/flarum-ext-grouped-notifications](https://www.nuget.org/packages/ekumanov%2Fflarum-ext-grouped-notifications) | v1.0.0 | ekumanov | Shows everyone behind a grouped notification ("Anna, Bob and 3 others liked you… |
| 2026-12-14 15:12:59 | [klsoft/yii3-swoole](https://www.nuget.org/packages/klsoft%2Fyii3-swoole) | 1.0.0 |  | The package provides the Swoole HTTP server for the Yii3 application |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
