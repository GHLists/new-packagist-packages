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

## Latest list — 2026-12-17 11:20 UTC

New packages created between 2026-12-17 10:22 UTC and 2026-12-17 11:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-17T11-20-22-858423Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-17 10:25:24 | [stratecode/php-profiler](https://www.nuget.org/packages/stratecode%2Fphp-profiler) | v0.1.0 |  | PHP profiling extension written in Rust: call tree, wall time, memory, SQL (PDO… |
| 2026-12-17 10:28:05 | [notificaciones-fehacientes/sdk](https://www.nuget.org/packages/notificaciones-fehacientes%2Fsdk) | v0.2.0 |  | SDK oficial de la API de Notificaciones Fehacientes: burofax postal, email cert… |
| 2026-12-17 10:29:36 | [romain-genin/symfony-folio](https://www.nuget.org/packages/romain-genin%2Fsymfony-folio) | v1.1.0 |  | Folio — éditeur WYSIWYG Alpine.js et Tailwind, avec bundle Symfony. |
| 2026-12-17 10:43:02 | [mentorsync/facturare-firma-cui-anaf](https://www.nuget.org/packages/mentorsync%2Ffacturare-firma-cui-anaf) | v1.2.4 | MentorSync | Facturare pe firmă cu CUI din ANAF pentru WooCommerce: denumirea firmei, Reg. C… |
| 2026-12-17 10:43:08 | [mentorsync/mentorsync-woocommerce](https://www.nuget.org/packages/mentorsync%2Fmentorsync-woocommerce) | v0.1.1 | MentorSync | Acces anticipat: leagă WooCommerce de MentorSync, care va trimite comenzile în… |
| 2026-12-17 10:45:58 | [kariricode/saml](https://www.nuget.org/packages/kariricode%2Fsaml) | v1.0.0 | Walmir Silva | SAML 2.0 for KaririCode service providers: AuthnRequest over HTTP-Redirect and… |
| 2026-12-17 10:50:25 | [itmosoft/laravel-access-control](https://www.nuget.org/packages/itmosoft%2Flaravel-access-control) | v0.5.0 |  | Role-based and permission-based authorization for Laravel applications. |
| 2026-12-17 11:01:18 | [webficial/mageos-launcher](https://www.nuget.org/packages/webficial%2Fmageos-launcher) | 1.0.0 | Webficial Technologies | Mage-OS Admin Launcher: hybrid navigation, native database and OpenSearch catal… |
| 2026-12-17 11:15:55 | [adachsoft/codegen-mcp-tools](https://www.nuget.org/packages/adachsoft%2Fcodegen-mcp-tools) | v0.1.0 | Arkadiusz Adach | A codegen-core source that generates MCP tools for a Symfony application from A… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
