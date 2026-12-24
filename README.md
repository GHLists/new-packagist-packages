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

## Latest list — 2026-12-24 10:20 UTC

New packages created between 2026-12-24 09:19 UTC and 2026-12-24 10:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-24T10-20-01-934285Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-24 09:19:14 | [overtrue/flysystem-oss](https://www.nuget.org/packages/overtrue%2Fflysystem-oss) | v1.0.0 | overtrue | Flysystem adapter for Alibaba Cloud OSS storage. |
| 2026-12-24 09:22:50 | [alibabacloud/qwen2bscan-20261109](https://www.nuget.org/packages/alibabacloud%2Fqwen2bscan-20261109) | 1.0.0 | Alibaba Cloud SDK | Alibaba Cloud Qwen2BScan (20261109) SDK Library for PHP |
| 2026-12-24 09:25:50 | [diepxuan/laravel-catalog](https://www.nuget.org/packages/diepxuan%2Flaravel-catalog) | 3.6.4 | Tran Ngoc Duc | Catalog package for DXPanel |
| 2026-12-24 09:34:26 | [overtrue/laravel-filesystem-oss](https://www.nuget.org/packages/overtrue%2Flaravel-filesystem-oss) | v1.0.0 | overtrue | Alibaba Cloud OSS storage filesystem for Laravel. |
| 2026-12-24 09:49:11 | [dshovchko/flarum-lazy-xslt](https://www.nuget.org/packages/dshovchko%2Fflarum-lazy-xslt) | v1.0.0 | Dmytro Shovchko | Defer Flarum 2.1's WASM XSLT polyfill until the post composer is opened, removi… |
| 2026-12-24 10:04:33 | [oriel/oriel](https://www.nuget.org/packages/oriel%2Foriel) | v0.1.0 | P. K. Tharindu | Server-driven UI for Laravel: PHP schema builders that serialise to a wire tree… |
| 2026-12-24 10:10:36 | [uams-web/aether-lms](https://www.nuget.org/packages/uams-web%2Faether-lms) | v0.1.0 | UAMS Web Services; Josh Daugh… | Courses, lessons, topics, quizzes, enrollment, progress and certificates for UA… |
| 2026-12-24 10:18:28 | [zdenekgebauer/codeception-email-mailpit](https://www.nuget.org/packages/zdenekgebauer%2Fcodeception-email-mailpit) | 1.0.0 | Eric Martel; Lamoda developer… | Provides test helpers for Codeception when testing email functionality with Mai… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
