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

## Latest list — 2026-12-28 23:20 UTC

New packages created between 2026-12-28 22:18 UTC and 2026-12-28 23:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-28T23-20-59-390787Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-28 22:36:58 | [ikidnapmyself/laravel-double-entry-ledger](https://www.nuget.org/packages/ikidnapmyself%2Flaravel-double-entry-ledger) | v0.1.0 | Burak | Laravel double-entry ledger, tamper-evident and multi-currency, with a hash cha… |
| 2026-12-28 22:37:02 | [ikidnapmyself/laravel-ai-cost-tracker](https://www.nuget.org/packages/ikidnapmyself%2Flaravel-ai-cost-tracker) | v0.1.1 | Burak | Laravel AI cost tracker: records every OpenAI, Anthropic and Gemini call, price… |
| 2026-12-28 22:37:06 | [ikidnapmyself/laravel-ai-billing](https://www.nuget.org/packages/ikidnapmyself%2Flaravel-ai-billing) | v0.1.0 | Burak | Laravel AI billing: charge users credits for AI usage, with holds, settlement a… |
| 2026-12-28 22:41:54 | [mohamedlaminetbal/laravel-handy](https://www.nuget.org/packages/mohamedlaminetbal%2Flaravel-handy) | v1.0.0 |  | Handy little tools for Laravel developers. |
| 2026-12-28 22:57:02 | [allanzico/new-laravel-project](https://www.nuget.org/packages/allanzico%2Fnew-laravel-project) | v1.0.0 | allanzico | Portable Laravel Starter CLI and generator package |
| 2026-12-28 23:02:18 | [ericktucto/touch-data](https://www.nuget.org/packages/ericktucto%2Ftouch-data) | v0.1.0 | Erick Tucto | Typed and validated objects (DTOs) from the body, query and path of the routes… |
| 2026-12-28 23:02:50 | [kipwise/mautic-kipwise-agent](https://www.nuget.org/packages/kipwise%2Fmautic-kipwise-agent) | 1.0.0 | Kipwise Inc. | Kipwise Agent for Mautic: connect Kipwise Agent to this Mautic with one click,… |
| 2026-12-28 23:02:54 | [matheu46/moodle-local_quicknote](https://www.nuget.org/packages/matheu46%2Fmoodle-local_quicknote) | v0.15.2 | Matheus Mathias | Moodle local plugin that lets students highlight quotes, write notes in a nativ… |
| 2026-12-28 23:04:35 | [damienharper/adf-bundle](https://www.nuget.org/packages/damienharper%2Fadf-bundle) | 1.0.0 | Damien Harper | Symfony bundle for the Atlassian Document Format (ADF) of Jira and Confluence:… |
| 2026-12-28 23:20:27 | [adachsoft/trading-contracts](https://www.nuget.org/packages/adachsoft%2Ftrading-contracts) | v0.1.0 | Arkadiusz Adach | Provider-independent PHP contracts for spot trading of currencies, cryptocurren… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
