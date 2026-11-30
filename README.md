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

## Latest list — 2026-11-30 09:21 UTC

New packages created between 2026-11-30 08:23 UTC and 2026-11-30 09:21 UTC.

[Full CSV](data/new-packagist-packages-2026-11-30T09-21-00-17966Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-11-30 08:38:29 | [ctxflow/semconv](https://www.nuget.org/packages/ctxflow%2Fsemconv) | v0.2.2 |  | ctxflow semantic conventions (C1-C7): attribute name constants, generated from… |
| 2026-11-30 08:38:31 | [ctxflow/otel](https://www.nuget.org/packages/ctxflow%2Fotel) | v0.2.2 |  | ctxflow for PHP: OpenTelemetry distribution that puts the conversation and the… |
| 2026-11-30 08:38:33 | [ctxflow/otel-prism](https://www.nuget.org/packages/ctxflow%2Fotel-prism) | v0.2.2 |  | ctxflow for Laravel/Prism: GenAI spans for the text and structured calls of Lar… |
| 2026-11-30 08:41:14 | [koderia-creative-lab/laravel-google-workspace](https://www.nuget.org/packages/koderia-creative-lab%2Flaravel-google-workspace) | v1.0.0 | Koderia Creative Lab | A modern Laravel wrapper around google/apiclient for Google Workspace Admin Dir… |
| 2026-11-30 08:55:57 | [run-as-root/module-agentic-commerce-protocol](https://www.nuget.org/packages/run-as-root%2Fmodule-agentic-commerce-protocol) | 0.1.0 | Run_As_Root | Magento 2 Extension for the Agentic Commerce Protocol - Enable ChatGPT purchases |
| 2026-11-30 09:01:45 | [oxmark/oxmark-php-ext](https://www.nuget.org/packages/oxmark%2Foxmark-php-ext) | v0.1.0 |  | Native PHP extension for Comark Markdown, syntax highlighting, and Mermaid SVG. |
| 2026-11-30 09:01:54 | [run_as_root/ext-magento2-product-priorities](https://www.nuget.org/packages/run_as_root%2Fext-magento2-product-priorities) | 1.0.0 |  | This module provides a product priorities column inside Admin Products Grid. |
| 2026-11-30 09:02:39 | [squidweb/laravel-socialhub-client](https://www.nuget.org/packages/squidweb%2Flaravel-socialhub-client) | v0.1.0 |  | Laravel-client voor SocialHub: berichten publiceren en inplannen op Facebook en… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
