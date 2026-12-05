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

## Latest list — 2026-12-05 22:20 UTC

New packages created between 2026-12-05 21:21 UTC and 2026-12-05 22:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-05T22-20-29-0737Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-05 21:34:05 | [gateshard/sdk](https://www.nuget.org/packages/gateshard%2Fsdk) | v1.0.0 |  | Official Plugin & Theme Development Stubs for Gateshard |
| 2026-12-05 21:49:24 | [saatpilot/botanical-synonyms](https://www.nuget.org/packages/saatpilot%2Fbotanical-synonyms) | v1.0.0 | Steffen Bauer | Botanical synonyms (Catalogue of Life), accepted names, families and English co… |
| 2026-12-05 21:50:26 | [saatpilot/typo3-botanical-synonyms](https://www.nuget.org/packages/saatpilot%2Ftypo3-botanical-synonyms) | 1.0.0 | Steffen Bauer | TYPO3 plugin and Fluid ViewHelper for botanical synonyms, accepted names, famil… |
| 2026-12-05 21:50:56 | [hydrakit/http-client](https://www.nuget.org/packages/hydrakit%2Fhttp-client) | v0.33.0 | William Hleucka | A PSR-18 HTTP client for Hydra, on curl: http and https only, short timeouts, a… |
| 2026-12-05 21:51:51 | [callismart/cache](https://www.nuget.org/packages/callismart%2Fcache) | v1.0.0 | Callistus Nwachukwu | PHP 8.1+ cache library: one API over APCu, Redis, Memcached, SQLite and an in-m… |
| 2026-12-05 21:53:32 | [studeo/identity-livewire](https://www.nuget.org/packages/studeo%2Fidentity-livewire) | v0.1.0 |  | The Livewire 4 frontend of studeo/identity. |
| 2026-12-05 21:54:55 | [0x15f/php-tinql](https://www.nuget.org/packages/0x15f%2Fphp-tinql) | v1.0.0 | Jake Casto | An independent, in-process TinQL parser and text matcher for PHP. |
| 2026-12-05 22:05:56 | [estaheri/easytel-framework](https://www.nuget.org/packages/estaheri%2Feasytel-framework) | v1.0.0 | Esmaeil Taheri | A lightweight, bot-first PHP framework for building Telegram bots with the Easy… |
| 2026-12-05 22:15:06 | [devkavod/mucrm-framework](https://www.nuget.org/packages/devkavod%2Fmucrm-framework) | 1.0.0 | André Junior de Souza | MUCRM Game Framework - Desenvolva de forma livre. |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
