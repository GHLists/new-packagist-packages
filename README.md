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

## Latest list — 2026-12-07 10:21 UTC

New packages created between 2026-12-07 09:20 UTC and 2026-12-07 10:21 UTC.

[Full CSV](data/new-packagist-packages-2026-12-07T10-21-45-991463Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-07 09:24:30 | [sario/crud-datatable](https://www.nuget.org/packages/sario%2Fcrud-datatable) | v1.0.1 | Sario | Zero-jQuery, dual-theme (Tailwind Light/Dark & Bootstrap 5) Server-Side DataTab… |
| 2026-12-07 09:25:17 | [paymos/kirby-paymos](https://www.nuget.org/packages/paymos%2Fkirby-paymos) | 1.0.0 | Paymos Labs | Official Paymos custodial crypto payment gateway plugin for Kirby CMS — accept… |
| 2026-12-07 09:25:23 | [libarea/blog](https://www.nuget.org/packages/libarea%2Fblog) | v0.2 | Evgeny Konchik | Blog / mini-CMS built on the HLEB2 framework: Twig themes, EditorJS editor, plu… |
| 2026-12-07 09:26:39 | [kabinet/core](https://www.nuget.org/packages/kabinet%2Fcore) | v0.1.0 |  | Build business applications in Rust, PHP or Go. Customize everything in Vue. Th… |
| 2026-12-07 09:26:49 | [kabinet/laravel](https://www.nuget.org/packages/kabinet%2Flaravel) | v0.1.0 |  | The kabinet core on Laravel: Eloquent, policies, the queue and the app's broadc… |
| 2026-12-07 09:49:18 | [relay-php/relay](https://www.nuget.org/packages/relay-php%2Frelay) | v1.22.0 |  | Framework-agnostic LLM framework for PHP — one AI facade for DeepSeek/Qwen/Clau… |
| 2026-12-07 09:50:01 | [kitus/kitus-php](https://www.nuget.org/packages/kitus%2Fkitus-php) | v0.1.0 | QD Sols | PHP SDK for the Kitus API — EU VAT (VIES) and French company (Sirene) checks, e… |
| 2026-12-07 09:55:24 | [kraenzle-ritter/markdown-to-xml](https://www.nuget.org/packages/kraenzle-ritter%2Fmarkdown-to-xml) | v0.1.0 |  | Configurable Markdown to XML (TEI, EAD 2002, EAD3) conversion on top of league/… |
| 2026-12-07 09:56:47 | [rayo-sms/rayo-sms-php-sdk](https://www.nuget.org/packages/rayo-sms%2Frayo-sms-php-sdk) | v1.0.0 | Rayo SMS | Official PHP SDK for the Rayo SMS Gateway API |
| 2026-12-07 10:07:42 | [klehm/content-blocks-media](https://www.nuget.org/packages/klehm%2Fcontent-blocks-media) | v1.6.0 | Clément Muller | Media library for ContentBlocks: pick a file already uploaded, with folders, al… |
| 2026-12-07 10:07:59 | [klehm/content-blocks-seo](https://www.nuget.org/packages/klehm%2Fcontent-blocks-seo) | v1.6.0 | Clément Muller | On-page SEO audit for ContentBlocks — heading outline, alt text, link text and… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
