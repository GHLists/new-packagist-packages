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

## Latest list — 2026-12-11 19:20 UTC

New packages created between 2026-12-11 18:22 UTC and 2026-12-11 19:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-11T19-20-09-818969Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-11 18:22:51 | [voikit/connector](https://www.nuget.org/packages/voikit%2Fconnector) | v1.2.1 | Voikit | Connect any store, CMS, CRM or in-house system to Voikit: sync products, FAQ an… |
| 2026-12-11 18:30:35 | [datalogix/laravel-datatable](https://www.nuget.org/packages/datalogix%2Flaravel-datatable) | v1.0.0 | Ricardo Gobbo de Souza | Server-driven data tables for Laravel and Livewire: columns, search, filters, s… |
| 2026-12-11 18:31:03 | [charchy/send-laravel](https://www.nuget.org/packages/charchy%2Fsend-laravel) | v0.1.0 | Charchy | The official Laravel package for Charchy Send — transactional email from your o… |
| 2026-12-11 18:32:21 | [kazio/smssender](https://www.nuget.org/packages/kazio%2Fsmssender) | v1.0.1 | Kazik Karczewski | SMS sending in text and PDU mode through an AT modem |
| 2026-12-11 18:55:05 | [jules-mahounou/quietcount](https://www.nuget.org/packages/jules-mahounou%2Fquietcount) | v0.1.0 | Jules TODJINOU | Cookieless, privacy-friendly page view counter for PHP: daily views and unique… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
