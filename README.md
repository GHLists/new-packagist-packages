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

## Latest list — 2026-12-02 16:20 UTC

New packages created between 2026-12-02 15:20 UTC and 2026-12-02 16:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-02T16-20-52-656295Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-02 15:25:45 | [veilio/sdk](https://www.nuget.org/packages/veilio%2Fsdk) | v1.0.1 | Veilio | Official Veilio SDK for PHP — data tokenization and cyber-resilience API client |
| 2026-12-02 15:27:41 | [hakhant/laravel-ai-context](https://www.nuget.org/packages/hakhant%2Flaravel-ai-context) | v1.0.0 |  | Machine-readable codebase context for AI assistants, with safe-refactor tooling… |
| 2026-12-02 15:36:39 | [klsoft/yii3-cms-entities](https://www.nuget.org/packages/klsoft%2Fyii3-cms-entities) | 1.0.0 |  | The package provides the entities required for creating websites managed by Yii… |
| 2026-12-02 15:45:07 | [klsoft/yii3-cms-auth-bootstrap5](https://www.nuget.org/packages/klsoft%2Fyii3-cms-auth-bootstrap5) | 1.0.0 |  | This package provides the authentication part of the Yii3 CMS, which is built u… |
| 2026-12-02 15:48:25 | [stijnhau/push-bundle](https://www.nuget.org/packages/stijnhau%2Fpush-bundle) | v0.1.0 |  | Web Push (browser notifications) for Symfony apps: subscriptions per user and b… |
| 2026-12-02 15:49:32 | [pushinbr/pam-telegram-web](https://www.nuget.org/packages/pushinbr%2Fpam-telegram-web) | v0.1.0 |  | Persistent Telegram Web client for PHP on PAM: QR login, chats, history, messag… |
| 2026-12-02 15:51:27 | [klsoft/yii3-cms-admin-bootstrap5](https://www.nuget.org/packages/klsoft%2Fyii3-cms-admin-bootstrap5) | 1.0.0 |  | This package provides the administrative part of the Yii3 CMS, which is built u… |
| 2026-12-02 15:53:31 | [avalynx/avalynx-animate](https://www.nuget.org/packages/avalynx%2Favalynx-animate) | 1.0.0 | Juergen Schwind and the Avaly… | AvalynxAnimate is a lightweight vanilla JavaScript animation library with scrol… |
| 2026-12-02 15:54:15 | [imagex/coding-standards](https://www.nuget.org/packages/imagex%2Fcoding-standards) | 1.0.0 | Robert Phillips | Provides PHP_CodeSniffer rules and sniffs for ImageX coding standards. |
| 2026-12-02 15:58:06 | [klsoft/yii3-cms-site-bootstrap5](https://www.nuget.org/packages/klsoft%2Fyii3-cms-site-bootstrap5) | 1.0.0 |  | The package provides a website built using the Bootstrap 5 framework and manage… |
| 2026-12-02 15:58:07 | [restruct/silverstripe-editor-datafields](https://www.nuget.org/packages/restruct%2Fsilverstripe-editor-datafields) | 1.0.0 | Restruct | TinyMCE plugin for placeholder data fields in the HTML editor, stored as templa… |
| 2026-12-02 16:04:45 | [imagex/composer-patches](https://www.nuget.org/packages/imagex%2Fcomposer-patches) | 1.0.1 | Robert Phillips | Provides a GNU patcher fallback for Composer Patches v2. |
| 2026-12-02 16:13:14 | [eugene-erg/dbal-icu-i18n-translator](https://www.nuget.org/packages/eugene-erg%2Fdbal-icu-i18n-translator) | 1.0.0 |  | Doctrine DBAL storage for eugene-erg/icu-i18n-translator: the translation memor… |
| 2026-12-02 16:13:26 | [eugene-erg/sync-icu-i18n-translator](https://www.nuget.org/packages/eugene-erg%2Fsync-icu-i18n-translator) | 1.0.0 |  | Keeps a folder of translation files in step with its source language through eu… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
