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

## Latest list — 2026-12-01 15:21 UTC

New packages created between 2026-12-01 14:20 UTC and 2026-12-01 15:21 UTC.

[Full CSV](data/new-packagist-packages-2026-12-01T15-21-52-428133Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-01 14:22:37 | [nubos/starterkit](https://www.nuget.org/packages/nubos%2Fstarterkit) | v1.66.0 |  | A Laravel starter kit for multi-tenant business applications. Start with teams,… |
| 2026-12-01 14:37:54 | [wikigods/laravel-installer](https://www.nuget.org/packages/wikigods%2Flaravel-installer) | v1.0.0 | Wikigods; Rachid Laasri; Jere… | Web installer and updater for Laravel 10 to 13 applications. Rewritten fork of… |
| 2026-12-01 14:38:10 | [uams-web/aether-shared](https://www.nuget.org/packages/uams-web%2Faether-shared) | v0.1.0 | UAMS Web Services; Josh Daugh… | Fields and utilities shared by more than one UAMS Aether Statamic add-on. |
| 2026-12-01 14:45:56 | [kirbydesk/kirby-newsroom](https://www.nuget.org/packages/kirbydesk%2Fkirby-newsroom) | 0.2.0 | Christian Fickinger | Blog and news for Kirby CMS – an extension of kirby-pagewizard |
| 2026-12-01 14:54:06 | [zeimoto/layout](https://www.nuget.org/packages/zeimoto%2Flayout) | v0.1.0 | zeimoto | An enhanced Kirby layout field with non-content layout rows. |
| 2026-12-01 15:11:48 | [cryptpays/laravel](https://www.nuget.org/packages/cryptpays%2Flaravel) | v0.1.0 |  | Official Laravel integration for the CryptPays PHP SDK |
| 2026-12-01 15:12:17 | [aseqbase/captcha](https://www.nuget.org/packages/aseqbase%2Fcaptcha) | v8.0 | Mohammad Fathi | CAPTCHA Plugin for aseqbase - Image generator CAPTCHA acceptor with admin panel |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
