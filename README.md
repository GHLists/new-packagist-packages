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

## Latest list — 2026-12-08 09:21 UTC

New packages created between 2026-12-08 08:21 UTC and 2026-12-08 09:21 UTC.

[Full CSV](data/new-packagist-packages-2026-12-08T09-21-59-819437Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-08 08:24:24 | [nandordudas/plumber-database](https://www.nuget.org/packages/nandordudas%2Fplumber-database) | v0.1.0 | Nandor Dudas | A thin PDO layer for PHP 8.5 that returns Result values: MySQL, PostgreSQL and… |
| 2026-12-08 08:24:39 | [nandordudas/plumber-frankenphp](https://www.nuget.org/packages/nandordudas%2Fplumber-frankenphp) | v0.1.0 | Nandor Dudas | FrankenPHP worker runtime for nandordudas/plumber-php: boot once, serve many re… |
| 2026-12-08 08:30:32 | [klsoft/yii3-cms-auth-bootstrap5](https://www.nuget.org/packages/klsoft%2Fyii3-cms-auth-bootstrap5) | 1.0.0 |  | This package provides the authentication part of the Yii3 CMS, which is built u… |
| 2026-12-08 08:35:18 | [klsoft/yii3-cms-admin-bootstrap5](https://www.nuget.org/packages/klsoft%2Fyii3-cms-admin-bootstrap5) | 1.0.0 |  | This package provides the administrative part of the Yii3 CMS, which is built u… |
| 2026-12-08 08:36:05 | [fastlara/framework](https://www.nuget.org/packages/fastlara%2Fframework) | v13.45.0 | Taylor Otwell | The performance-focused distribution of the Laravel framework. |
| 2026-12-08 08:36:05 | [fastlara/laravel](https://www.nuget.org/packages/fastlara%2Flaravel) | v13.11.0 |  | The starter application for FastLara. |
| 2026-12-08 08:36:05 | [fastlara/octane](https://www.nuget.org/packages/fastlara%2Foctane) | v2.26.0 | Taylor Otwell | Supercharge your Laravel application's performance. |
| 2026-12-08 08:36:05 | [fastlara/serializable-closure](https://www.nuget.org/packages/fastlara%2Fserializable-closure) | v2.2.0 | Taylor Otwell; Nuno Maduro | Optimized Laravel Serializable Closure for PHP. |
| 2026-12-08 08:40:10 | [klsoft/yii3-cms](https://www.nuget.org/packages/klsoft%2Fyii3-cms) | 1.0.0 |  | A content management system based on the Yii3 framework that uses the Doctrine… |
| 2026-12-08 08:40:16 | [deburca/drupal-mail-filter](https://www.nuget.org/packages/deburca%2Fdrupal-mail-filter) | 1.0.0 |  | Stops Drupal sending mail to configured recipient domains. |
| 2026-12-08 09:02:40 | [charm/go-template](https://www.nuget.org/packages/charm%2Fgo-template) | 0.1.0 | Frode Børli | Go's text/template in PHP: pipelines, range/with/define/template/block, printf… |
| 2026-12-08 09:04:30 | [3neti/x-api-jetinno](https://www.nuget.org/packages/3neti%2Fx-api-jetinno) | v0.1.1 |  | Jetinno protocol driver for x-api |
| 2026-12-08 09:04:31 | [3neti/x-api](https://www.nuget.org/packages/3neti%2Fx-api) | v0.1.1 |  | Vendor integration gateway contracts and driver registry |
| 2026-12-08 09:07:30 | [charm/jinja](https://www.nuget.org/packages/charm%2Fjinja) | 0.1.0 | Frode Børli | Jinja templates in PHP, as Hugging Face chat templates use them, verified byte… |
| 2026-12-08 09:07:51 | [skymoonsun/translation-bundle](https://www.nuget.org/packages/skymoonsun%2Ftranslation-bundle) | v0.1.0 |  | Symfony bundle that resolves message keys from remotely published translations… |
| 2026-12-08 09:18:57 | [adachsoft/mailbox-local](https://www.nuget.org/packages/adachsoft%2Fmailbox-local) | v0.1.0 | Arkadiusz Adach | A local mailbox adapter with SQLite-backed search and RFC 822 message storage. |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
