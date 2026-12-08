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

## Latest list — 2026-12-08 18:18 UTC

New packages created between 2026-12-08 17:19 UTC and 2026-12-08 18:18 UTC.

[Full CSV](data/new-packagist-packages-2026-12-08T18-18-54-107015Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-08 17:34:06 | [itxshakil/laravel-form-shield-filament](https://www.nuget.org/packages/itxshakil%2Flaravel-form-shield-filament) | v1.0.0 | Shakil Alam | A Filament panel plugin for Form Shield: review quarantined form submissions an… |
| 2026-12-08 17:35:37 | [shankarg/laravel-salesforce](https://www.nuget.org/packages/shankarg%2Flaravel-salesforce) | v1.1.0 | Shankar Prakash G | A Laravel package for Salesforce API integration |
| 2026-12-08 17:43:24 | [adachsoft/event-trigger-contracts](https://www.nuget.org/packages/adachsoft%2Fevent-trigger-contracts) | v0.1.0 | Arkadiusz Adach | Framework-agnostic contracts for event-driven triggers that run actions with du… |
| 2026-12-08 17:47:16 | [shiwano/ggen](https://www.nuget.org/packages/shiwano%2Fggen) | v0.1.5 |  | Image, video, and audio generation on the local GPU |
| 2026-12-08 17:58:45 | [adachsoft/mailbox-events](https://www.nuget.org/packages/adachsoft%2Fmailbox-events) | v0.1.0 | Arkadiusz Adach | Converts mailbox changes into events for event-trigger integrations. |
| 2026-12-08 18:02:08 | [adachsoft/event-trigger](https://www.nuget.org/packages/adachsoft%2Fevent-trigger) | v0.1.0 | Arkadiusz Adach | Dispatches durable events to matching triggers and runs their actions with retr… |
| 2026-12-08 18:03:26 | [adachsoft/event-trigger-json-file](https://www.nuget.org/packages/adachsoft%2Fevent-trigger-json-file) | v0.1.0 | Arkadiusz Adach | JSON file repositories for event-trigger: triggers, event inbox and deliveries… |
| 2026-12-08 18:06:36 | [el-choco/subforums](https://www.nuget.org/packages/el-choco%2Fsubforums) | 0.1.0-beta.1 | el-choco | A theme-adaptive subforum overview with child categories and recent discussions… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
