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

## Latest list — 2026-12-22 11:19 UTC

New packages created between 2026-12-22 10:20 UTC and 2026-12-22 11:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-22T11-19-56-095626Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-22 10:23:13 | [lapis/ai-assistant](https://www.nuget.org/packages/lapis%2Fai-assistant) | v1.0.0 |  | AI writing assistant for Lapis CMS (rewrite, meta descriptions, alt text) |
| 2026-12-22 10:23:13 | [lapis/ai-translate](https://www.nuget.org/packages/lapis%2Fai-translate) | v1.0.0 |  | AI translation for Lapis CMS (DeepL and OpenAI-compatible LLMs into drafts) |
| 2026-12-22 10:23:14 | [lapis/ab-test](https://www.nuget.org/packages/lapis%2Fab-test) | v1.0.0 |  | Cookie-based A/B testing with conversion tracking and significance for Lapis CMS |
| 2026-12-22 10:23:14 | [lapis/agency-dashboard](https://www.nuget.org/packages/lapis%2Fagency-dashboard) | v1.0.0 |  | Multi-site monitoring dashboard for Lapis CMS agencies (uptime, versions, backu… |
| 2026-12-22 10:23:14 | [lapis/newsletter](https://www.nuget.org/packages/lapis%2Fnewsletter) | v1.0.0 |  | Newsletter signup component and Mailchimp/Brevo sync for Lapis CMS |
| 2026-12-22 10:36:51 | [podcasthosting/podscribe-sdk](https://www.nuget.org/packages/podcasthosting%2Fpodscribe-sdk) | v1.0.1 |  | PHP SDK for the Podscribe API of podscribe.de: podcast transcription, show note… |
| 2026-12-22 10:37:32 | [genie/tree](https://www.nuget.org/packages/genie%2Ftree) | v0.1.0 |  | A framework-independent PHP library for building and traversing hierarchical tr… |
| 2026-12-22 10:41:24 | [icemanfx/articletemplates](https://www.nuget.org/packages/icemanfx%2Farticletemplates) | 2.0.0-beta.4 | Falko Müller | Vordefinierte Artikelvorlagen (Artikel mit Modulblöcken) in leere Artikel einfü… |
| 2026-12-22 10:41:33 | [veselo/client](https://www.nuget.org/packages/veselo%2Fclient) | v1.0.0 | Veselo AI | Zero-dependency PHP client for Veselo AI (veselo.ai) — unified OpenAI & Anthrop… |
| 2026-12-22 10:50:48 | [stijnhau/locale-bundle](https://www.nuget.org/packages/stijnhau%2Flocale-bundle) | v0.1.0 |  | Language switcher for Symfony apps: a visitor's pick is kept in the session, a… |
| 2026-12-22 11:13:07 | [ladumor/laravel-veil](https://www.nuget.org/packages/ladumor%2Flaravel-veil) | v0.1.0 | Shailesh Ladumor | Keep personal data out of your AI prompts. Masks national IDs, tax numbers, pho… |
| 2026-12-22 11:17:53 | [teletraff/telegram-mcp-php](https://www.nuget.org/packages/teletraff%2Ftelegram-mcp-php) | v0.1.0 | TeleTraff Research | Minimal PHP client for TeleTraff Remote MCP (Streamable HTTP 2025-11-25) with o… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
