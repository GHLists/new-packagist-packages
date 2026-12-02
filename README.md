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

## Latest list — 2026-12-02 07:19 UTC

New packages created between 2026-12-02 06:19 UTC and 2026-12-02 07:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-02T07-19-24-610905Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-02 06:31:24 | [tibor-src/grok-sdk-laravel](https://www.nuget.org/packages/tibor-src%2Fgrok-sdk-laravel) | v0.2.13 |  | Unofficial Laravel integration for tibor-src/grok-sdk-php. |
| 2026-12-02 06:43:31 | [relay-php/relay](https://www.nuget.org/packages/relay-php%2Frelay) | v1.6.2 |  | Framework-agnostic, production-ready LLM gateway client for PHP — Chinese provi… |
| 2026-12-02 06:57:54 | [se7enxweb/exp_app_store](https://www.nuget.org/packages/se7enxweb%2Fexp_app_store) | v1.0.0 | 7x | The App Store of Exponential: find apps on Packagist.org and other sources, see… |
| 2026-12-02 07:06:50 | [activitysmith/laravel](https://www.nuget.org/packages/activitysmith%2Flaravel) | v0.1.0 | ActivitySmith | ActivitySmith for Laravel: send Push Notifications and Live Activities to your… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
