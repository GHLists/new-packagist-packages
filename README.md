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

## Latest list — 2026-12-16 13:22 UTC

New packages created between 2026-12-16 12:21 UTC and 2026-12-16 13:22 UTC.

[Full CSV](data/new-packagist-packages-2026-12-16T13-22-56-435652Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-16 12:34:14 | [mhinspeya/module-plugin-monitor](https://www.nuget.org/packages/mhinspeya%2Fmodule-plugin-monitor) | 1.0.0 | MHinspeya | Central Magento 2 Admin monitoring solution for tracking MHinspeya plugin insta… |
| 2026-12-16 12:36:27 | [mhinspeya/module-monitor-client](https://www.nuget.org/packages/mhinspeya%2Fmodule-monitor-client) | 1.0.0 | MHinspeya | Lightweight read-only Magento 2 agent exposing authenticated MHinspeya module v… |
| 2026-12-16 12:43:18 | [maatify/php-language-core](https://www.nuget.org/packages/maatify%2Fphp-language-core) | v1.0.0-rc.1 | Maatify | PHP library for the language registry: language identity, presentation settings… |
| 2026-12-16 12:44:04 | [jawitold/better-api-doc-bundle](https://www.nuget.org/packages/jawitold%2Fbetter-api-doc-bundle) | v1.0.0 | JaWitold | Keep NelmioApiDocBundle, get a better docs page: dark mode, Ctrl+K search, sign… |
| 2026-12-16 12:48:20 | [wasm-php/wasm-php](https://www.nuget.org/packages/wasm-php%2Fwasm-php) | v0.2.1 |  | WebAssembly interpreter and standalone PHP AOT compiler |
| 2026-12-16 12:52:29 | [gouveatech/minify](https://www.nuget.org/packages/gouveatech%2Fminify) | v0.1.1 | Angelo Gouvêa | Dependency-free CSS and JavaScript minifier for PHP, built on real tokenizers a… |
| 2026-12-16 12:58:47 | [wasm-php/quickjs](https://www.nuget.org/packages/wasm-php%2Fquickjs) | v0.1.1 |  | QuickJS JavaScript runtime powered by Wasm PHP |
| 2026-12-16 13:21:57 | [organiseyou/llm-gateway](https://www.nuget.org/packages/organiseyou%2Fllm-gateway) | v0.1.0 |  | One PHP interface to many LLM providers: neutral requests in, neutral answers o… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
