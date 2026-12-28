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

## Latest list — 2026-12-28 20:21 UTC

New packages created between 2026-12-28 19:22 UTC and 2026-12-28 20:21 UTC.

[Full CSV](data/new-packagist-packages-2026-12-28T20-21-32-444718Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-28 19:23:00 | [shiplico/shiplico-shopware](https://www.nuget.org/packages/shiplico%2Fshiplico-shopware) | 0.1.0 | Shiplico | Shopware plugin that shows the carriers of Shiplico at the checkout, sends the… |
| 2026-12-28 19:24:27 | [runguard/sdk](https://www.nuget.org/packages/runguard%2Fsdk) | v1.0.0 | Robion Systems BV | Send the errors of your PHP app to RunGuard, where your own AI can read and fix… |
| 2026-12-28 19:29:42 | [tryhackx/flarum-topic-rating](https://www.nuget.org/packages/tryhackx%2Fflarum-topic-rating) | v2.7.8 | TryHackX | Star ratings for Flarum topics: half stars, a window with the spread of ratings… |
| 2026-12-28 19:29:47 | [tryhackx/flarum-thumb-sliders](https://www.nuget.org/packages/tryhackx%2Fflarum-thumb-sliders) | v2.4.3 | TryHackX | Thumbnails of topics in the Flarum discussion list: a slider of the images from… |
| 2026-12-28 19:44:41 | [darory/dov](https://www.nuget.org/packages/darory%2Fdov) | v1.0.0 | Darory | PHP and Laravel client for DOV by Darory: upload videos, embed the protected pl… |
| 2026-12-28 20:07:16 | [yura1976/yii2-audit](https://www.nuget.org/packages/yura1976%2Fyii2-audit) | v1.0.1 | Yuriy Demchishin | Action log for Yii2 advanced apps: who did what and when, row changes "before →… |
| 2026-12-28 20:07:17 | [yura1976/yii2-rbac-manager](https://www.nuget.org/packages/yura1976%2Fyii2-rbac-manager) | v1.1.1 | Yuriy Demchishin | Section-based RBAC for Yii2 advanced admin panels: sections × view/edit/delete/… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
