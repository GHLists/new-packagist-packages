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

## Latest list — 2026-12-30 09:22 UTC

New packages created between 2026-12-30 08:21 UTC and 2026-12-30 09:22 UTC.

[Full CSV](data/new-packagist-packages-2026-12-30T09-22-22-950938Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-30 08:39:57 | [dskripchenko/laravel-admin-mascot](https://www.nuget.org/packages/dskripchenko%2Flaravel-admin-mascot) | v1.0.0 | Denis Skripchenko | An animated, replaceable mascot for dskripchenko/laravel-admin: reacts to what… |
| 2026-12-30 08:40:44 | [automatio/mautic-automatio-research](https://www.nuget.org/packages/automatio%2Fmautic-automatio-research) | 1.0.0 | Automatio | Ask an AI agent to look something up on the web, next to a Mautic contact, and… |
| 2026-12-30 08:43:52 | [monkeyscloud/monkeyslegion-poly-syntax](https://www.nuget.org/packages/monkeyscloud%2Fmonkeyslegion-poly-syntax) | v0.1.0 |  | Lightweight, zero-dependency PHP 8.4+ package for high-performance bidirectiona… |
| 2026-12-30 08:48:10 | [nowo-tech/provider-contracts](https://www.nuget.org/packages/nowo-tech%2Fprovider-contracts) | v0.1.0 | Héctor Franco Aceituno; Nowo.… | Framework-free ports between a bundle and its host application: who is acting,… |
| 2026-12-30 08:56:18 | [automatio/filament-automatio](https://www.nuget.org/packages/automatio%2Ffilament-automatio) | v1.0.0 | Automatio | Research on the web inside a Filament panel: ask the Automatio agent, read the… |
| 2026-12-30 08:59:28 | [automatio/yii2-automatio](https://www.nuget.org/packages/automatio%2Fyii2-automatio) | v1.0.0 | Automatio | Automatio for Yii 2: an application component for the agent API and a research… |
| 2026-12-30 09:06:51 | [infrangible/m2-sales-rule-price-list](https://www.nuget.org/packages/infrangible%2Fm2-sales-rule-price-list) | 1.0.0 | Andreas Knollmann | Adds a cart price rule action that sells products at fixed prices from a list o… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
