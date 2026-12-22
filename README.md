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

## Latest list — 2026-12-22 15:20 UTC

New packages created between 2026-12-22 14:19 UTC and 2026-12-22 15:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-22T15-20-05-071286Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-22 14:21:17 | [skrynya/laravel-shortflake](https://www.nuget.org/packages/skrynya%2Flaravel-shortflake) | 2026.12.1 | Serhii Nekhaienko | JavaScript-safe 53-bit Snowflake identifiers for Laravel with datacenter and wo… |
| 2026-12-22 14:36:23 | [nubos/starterkit](https://www.nuget.org/packages/nubos%2Fstarterkit) | v1.110.0 |  | A Laravel starter kit for multi-tenant business applications. Start with teams,… |
| 2026-12-22 14:37:11 | [adachsoft/ai-agent-memory-contracts](https://www.nuget.org/packages/adachsoft%2Fai-agent-memory-contracts) | v0.1.0 | Arkadiusz Adach | Typed contracts and immutable data types for layered AI agent memory. |
| 2026-12-22 14:41:27 | [logicarray/9radius](https://www.nuget.org/packages/logicarray%2F9radius) | v0.3.0 |  | PHP SDK for the 9radius (Radius Server) API: typed client, retries with idempot… |
| 2026-12-22 14:41:31 | [logicarray/9radius-laravel](https://www.nuget.org/packages/logicarray%2F9radius-laravel) | v0.3.0 |  | Laravel integration for the 9radius (Radius Server) PHP SDK: client binding and… |
| 2026-12-22 14:47:53 | [upturnstudio/module-aeo](https://www.nuget.org/packages/upturnstudio%2Fmodule-aeo) | 1.0.0 | Brideo | Answer engine optimisation for Magento: an OpenAI (ChatGPT) product feed, JSON-… |
| 2026-12-22 14:48:07 | [upturnstudio/module-ai-commerce](https://www.nuget.org/packages/upturnstudio%2Fmodule-ai-commerce) | 1.0.0 | Brideo | Product feeds for AI shopping surfaces, starting with the OpenAI (ChatGPT) prod… |
| 2026-12-22 14:57:03 | [skrynya/laravel-json-extra](https://www.nuget.org/packages/skrynya%2Flaravel-json-extra) | 2026.12.1 | Serhii Nekhaienko | Reusable JSON extra attributes, pivot metadata and virtual Eloquent columns. |
| 2026-12-22 15:05:00 | [damienharper/auditor-filament](https://www.nuget.org/packages/damienharper%2Fauditor-filament) | 1.0.0 | Damien Harper | Filament plugin for the auditor audit-log library: the audit log viewer in a pa… |
| 2026-12-22 15:11:38 | [ekumanov/flarum-ext-back-to-list](https://www.nuget.org/packages/ekumanov%2Fflarum-ext-back-to-list) | v1.0.0 | ekumanov | Moves a discussion to the top of the list when you reply to it, and adds a one-… |
| 2026-12-22 15:14:17 | [survos/notifier-bundle](https://www.nuget.org/packages/survos%2Fnotifier-bundle) | 2.47.51 |  | Send registration, tenant and comment activity to Mattermost through Symfony No… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
