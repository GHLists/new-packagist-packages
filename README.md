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

## Latest list — 2026-12-01 11:22 UTC

New packages created between 2026-12-01 10:22 UTC and 2026-12-01 11:22 UTC.

[Full CSV](data/new-packagist-packages-2026-12-01T11-22-24-451014Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-01 10:31:34 | [meetmage/module-abandoned-cart](https://www.nuget.org/packages/meetmage%2Fmodule-abandoned-cart) | v1.0.0 | Meet Shekhat | Free abandoned cart emails for Magento 2: a reminder sequence of up to 3 emails… |
| 2026-12-01 10:35:40 | [wearejust/statamic-ai-page-builder](https://www.nuget.org/packages/wearejust%2Fstatamic-ai-page-builder) | v0.1.0 | JUST | Draft Statamic 6 entries with AI (Anthropic or OpenAI) from a prompt, using the… |
| 2026-12-01 10:42:07 | [ramir1/laravel-pulsar](https://www.nuget.org/packages/ramir1%2Flaravel-pulsar) | v0.2.0 |  | Status endpoint for Pulsar monitoring (contract v0.1): the app writes check res… |
| 2026-12-01 10:43:11 | [anubit/gatekeeper](https://www.nuget.org/packages/anubit%2Fgatekeeper) | 1.0.0 | Anu Bhuvanendran Nair | Gatekeeper - Visual policy layer for the TYPO3 backend editing experience (cont… |
| 2026-12-01 10:52:30 | [nubos/starterkit](https://www.nuget.org/packages/nubos%2Fstarterkit) | v1.65.0 |  | A Laravel starter kit for multi-tenant business applications. Start with teams,… |
| 2026-12-01 10:57:44 | [alauddin020/zkteco](https://www.nuget.org/packages/alauddin020%2Fzkteco) | v2.0.0 | alauddin020 | ZKTeco attendance devices for Laravel: SDK client (old, comm-key and secure 600… |
| 2026-12-01 11:02:25 | [atoolo/oparl-bundle](https://www.nuget.org/packages/atoolo%2Foparl-bundle) | 1.0.0 | Felix Becker | Indexes OParl data (meetings, papers, organizations, ...) into the search index |
| 2026-12-01 11:19:43 | [ogzcnozdmr/notifier](https://www.nuget.org/packages/ogzcnozdmr%2Fnotifier) | v0.1.0 |  | Laravel client for a self-hosted notification service. |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
