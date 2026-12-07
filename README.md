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

## Latest list — 2026-12-07 18:21 UTC

New packages created between 2026-12-07 17:20 UTC and 2026-12-07 18:21 UTC.

[Full CSV](data/new-packagist-packages-2026-12-07T18-21-20-222595Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-07 17:23:13 | [ytgov/yg-drupal-feedback](https://www.nuget.org/packages/ytgov%2Fyg-drupal-feedback) | 1.0.0 |  | The Government of Yukon "Feedback as a service" link for Drupal, as a block. |
| 2026-12-07 17:45:19 | [umohpyro/nuvion](https://www.nuget.org/packages/umohpyro%2Fnuvion) | v0.1.0 |  | Unofficial PHP client for the Nuvion API. Runs on shared hosting: no dependenci… |
| 2026-12-07 17:49:26 | [nubos/starterkit](https://www.nuget.org/packages/nubos%2Fstarterkit) | v1.83.0 |  | A Laravel starter kit for multi-tenant business applications. Start with teams,… |
| 2026-12-07 17:54:13 | [arabikit/laravel-hijri](https://www.nuget.org/packages/arabikit%2Flaravel-hijri) | v1.0.0 | Mohamed Haroun | Umm al-Qura (Hijri) dates for Laravel: conversion both ways, Carbon casts, a va… |
| 2026-12-07 18:05:59 | [pwsdotru/tg-markdown-parser](https://www.nuget.org/packages/pwsdotru%2Ftg-markdown-parser) | 1.0.0 | Aleksandr Novikov | Library for parse Telegram posts and messages for restore markdown |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
