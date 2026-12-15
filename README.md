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

## Latest list — 2026-12-15 16:20 UTC

New packages created between 2026-12-15 15:20 UTC and 2026-12-15 16:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-15T16-20-09-951497Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-15 15:24:10 | [prateekbhujel/zendtop](https://www.nuget.org/packages/prateekbhujel%2Fzendtop) | v0.1.0 | Pratik Bhujel | Zero-config, low-overhead PHP profiler and live terminal flamegraph powered by… |
| 2026-12-15 15:27:32 | [atk14/iso-date-time-field](https://www.nuget.org/packages/atk14%2Fiso-date-time-field) | v1.0 | ATK14 Development Team | Form field validating and normalizing date and time values in ISO format (YYYY-… |
| 2026-12-15 15:31:24 | [adachsoft/ai-agent-run-lib](https://www.nuget.org/packages/adachsoft%2Fai-agent-run-lib) | v0.1.0 | AdachSoft | Record and manage AI agent runs, events, background dispatch, reconciliation, a… |
| 2026-12-15 15:39:52 | [blocksign/esign-core](https://www.nuget.org/packages/blocksign%2Fesign-core) | v2026.12.15.1 |  | Shop-independent BlockSign rules and API client |
| 2026-12-15 15:49:24 | [alexandrebulete/ddd-testimonial-bundle](https://www.nuget.org/packages/alexandrebulete%2Fddd-testimonial-bundle) | 1.0.0 | Alexandre Bulete | Testimonials as a reusable DDD Bounded Context: what pupils and clients said, w… |
| 2026-12-15 15:51:18 | [alirezamiri1385/laravel-notificator-ir](https://www.nuget.org/packages/alirezamiri1385%2Flaravel-notificator-ir) | v1.0.0 | Alireza Miri | Multi-channel, multi-token Telegram/Bale notifications for Laravel via notifica… |
| 2026-12-15 15:53:18 | [adachsoft/ai-agent-api-lib](https://www.nuget.org/packages/adachsoft%2Fai-agent-api-lib) | v0.1.0 | AdachSoft | Framework-independent HTTP API layer for AI agents: use cases, response DTOs, e… |
| 2026-12-15 16:09:25 | [adachsoft/ai-agent-api-bundle](https://www.nuget.org/packages/adachsoft%2Fai-agent-api-bundle) | v0.1.0 | AdachSoft | Symfony bundle exposing the AI agent HTTP API (routing, controllers, JSON error… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
