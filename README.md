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

## Latest list — 2026-12-17 10:22 UTC

New packages created between 2026-12-17 09:22 UTC and 2026-12-17 10:22 UTC.

[Full CSV](data/new-packagist-packages-2026-12-17T10-22-05-747502Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-17 09:31:42 | [ahmedgoba/filament-bunny-stream](https://www.nuget.org/packages/ahmedgoba%2Ffilament-bunny-stream) | v1.0.2 |  | Bunny Stream videos for Laravel and Filament: upload straight from a Filament f… |
| 2026-12-17 09:32:12 | [alashqar/laravel-idempotency](https://www.nuget.org/packages/alashqar%2Flaravel-idempotency) | v1.0.0 | Mohammed Alashqar | Idempotent request handling for Laravel APIs — safe retries for payments and an… |
| 2026-12-17 09:37:54 | [occ-therapist/rich-editor-link-rel-for-filament](https://www.nuget.org/packages/occ-therapist%2Frich-editor-link-rel-for-filament) | v1.0.0 | Igor Clauss | Edit HTML rel attributes (sponsored, nofollow, external, …) on links in Filamen… |
| 2026-12-17 09:46:11 | [zhangzhangzui/yii2-storage](https://www.nuget.org/packages/zhangzhangzui%2Fyii2-storage) | v1.0.0 | zhangzhangzui | Yii2 unified file storage component - supports Local, Aliyun OSS, Tencent COS,… |
| 2026-12-17 09:52:23 | [simps/sms-sdk](https://www.nuget.org/packages/simps%2Fsms-sdk) | v0.1.0 |  | PHP client for the Simps SMS gateway |
| 2026-12-17 10:08:44 | [lyricvideomaker/lrc](https://www.nuget.org/packages/lyricvideomaker%2Flrc) | v1.0.0 |  | Read line-synced LRC files and generate SRT or WebVTT captions with millisecond… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
