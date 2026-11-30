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

## Latest list — 2026-11-30 12:19 UTC

New packages created between 2026-11-30 11:19 UTC and 2026-11-30 12:19 UTC.

[Full CSV](data/new-packagist-packages-2026-11-30T12-19-25-520129Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-11-30 11:25:23 | [streamfarm/sdk](https://www.nuget.org/packages/streamfarm%2Fsdk) | v0.1.0 |  | Библиотека для публичного API StreamFarm: трансляции, площадки, реклама, чат и… |
| 2026-11-30 11:29:13 | [laravel-tipi/db-schema](https://www.nuget.org/packages/laravel-tipi%2Fdb-schema) | v0.1.0 | Irakli | Declarative database schemas and safe migration generation for Laravel. |
| 2026-11-30 11:36:33 | [rikymds/magika-php](https://www.nuget.org/packages/rikymds%2Fmagika-php) | v1.0.0 | Riky | Detect the real type of a file from PHP with Google's Magika AI model. Works on… |
| 2026-11-30 11:48:35 | [shell/vmsp-sdk](https://www.nuget.org/packages/shell%2Fvmsp-sdk) | 0.0.1 | APIMatic Developer | SDK for Shell VMSP API |
| 2026-11-30 11:51:14 | [qoliber/agent-readiness](https://www.nuget.org/packages/qoliber%2Fagent-readiness) | 1.0.0 | qoliber | Public storefront discovery and search for agents on Magento. |
| 2026-11-30 11:51:16 | [qoliber/agent-readiness-audit](https://www.nuget.org/packages/qoliber%2Fagent-readiness-audit) | 1.0.0 | qoliber | Qoliber Agent Readiness Audit. Audit a store view's public storefront for AI ag… |
| 2026-11-30 11:51:19 | [qoliber/agent-readiness-bot-access](https://www.nuget.org/packages/qoliber%2Fagent-readiness-bot-access) | 1.0.0 | qoliber | Qoliber Agent Readiness. Audit AI crawler rules, Content Signals, and Web Bot A… |
| 2026-11-30 11:51:21 | [qoliber/agent-readiness-capabilities](https://www.nuget.org/packages/qoliber%2Fagent-readiness-capabilities) | 1.0.0 | qoliber | Qoliber Agent Readiness. Audit API catalogs, OAuth discovery, MCP and A2A cards… |
| 2026-11-30 11:51:24 | [qoliber/agent-readiness-commerce](https://www.nuget.org/packages/qoliber%2Fagent-readiness-commerce) | 1.0.0 | qoliber | Qoliber Agent Readiness. Audit x402, MPP, UCP, ACP, and AP2 agentic commerce di… |
| 2026-11-30 11:51:26 | [qoliber/agent-readiness-content](https://www.nuget.org/packages/qoliber%2Fagent-readiness-content) | 1.0.0 | qoliber | Qoliber Agent Readiness. Audit storefront Markdown negotiation and search disco… |
| 2026-11-30 11:51:28 | [qoliber/agent-readiness-discoverability](https://www.nuget.org/packages/qoliber%2Fagent-readiness-discoverability) | 1.0.0 | qoliber | Qoliber Agent Readiness. Audit robots.txt, sitemaps, HTTP Link discovery, and D… |
| 2026-11-30 11:51:31 | [qoliber/agent-readiness-markdown](https://www.nuget.org/packages/qoliber%2Fagent-readiness-markdown) | 1.0.0 | qoliber | Expose Agent Readiness search in Markdown Content storefront pages. |
| 2026-11-30 11:51:33 | [qoliber/agent-readiness-ucp](https://www.nuget.org/packages/qoliber%2Fagent-readiness-ucp) | 1.0.0 | qoliber | Advertise the enabled Qoliber UCP catalog in storefront agent discovery. |
| 2026-11-30 11:51:41 | [qoliber/markdown-content](https://www.nuget.org/packages/qoliber%2Fmarkdown-content) | 1.0.0 | qoliber | Qoliber Markdown Content - serves storefront pages as Markdown on the same URL… |
| 2026-11-30 11:51:44 | [qoliber/ucp](https://www.nuget.org/packages/qoliber%2Fucp) | 1.0.0 | qoliber | Qoliber UCP - Universal Commerce Protocol catalog discovery, search, lookup and… |
| 2026-11-30 11:51:46 | [qoliber/ucp-mcp](https://www.nuget.org/packages/qoliber%2Fucp-mcp) | 1.0.0 | qoliber | Optional MCP transport for the Qoliber UCP catalog on Magento. |
| 2026-11-30 11:54:48 | [qoliber/ai-readiness-suite](https://www.nuget.org/packages/qoliber%2Fai-readiness-suite) | 1.0.0 | qoliber | Qoliber storefront discovery, Markdown, UCP catalog access, and AI readiness au… |
| 2026-11-30 11:54:50 | [qoliber/ai-readiness-audit](https://www.nuget.org/packages/qoliber%2Fai-readiness-audit) | 1.0.0 | qoliber | AI Readiness Audit for Magento 2 and Mage-OS: audit what AI agents find on a st… |
| 2026-11-30 12:10:04 | [awengan/creem-hyperf](https://www.nuget.org/packages/awengan%2Fcreem-hyperf) | v0.1.0 | Awengan | Creem payment gateway client for Hyperf: container-bound client, typed DTOs, id… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
