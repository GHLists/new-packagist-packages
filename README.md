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

## Latest list — 2026-12-16 14:22 UTC

New packages created between 2026-12-16 13:22 UTC and 2026-12-16 14:22 UTC.

[Full CSV](data/new-packagist-packages-2026-12-16T14-22-00-723185Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-16 13:25:37 | [fsklabs/fsk-id-laravel](https://www.nuget.org/packages/fsklabs%2Ffsk-id-laravel) | v0.1.0 | FSK Labs | Laravel integration kit for FSK.ID: OpenID Connect sign-in (Socialite driver),… |
| 2026-12-16 13:37:12 | [kariricode/rate-limiter](https://www.nuget.org/packages/kariricode%2Frate-limiter) | v4.0.0 | Walmir Silva | Atomic, distributed rate limiting for PHP 8.4: token bucket, GCRA, fixed window… |
| 2026-12-16 13:42:45 | [wasm-php/quickjs](https://www.nuget.org/packages/wasm-php%2Fquickjs) | v0.1.4 |  | QuickJS JavaScript runtime powered by Wasm PHP |
| 2026-12-16 13:43:42 | [wasm-php/wasm-php](https://www.nuget.org/packages/wasm-php%2Fwasm-php) | v0.2.5 |  | WebAssembly interpreter and standalone PHP AOT compiler |
| 2026-12-16 13:46:04 | [outafrica/laravel-harmony-modules](https://www.nuget.org/packages/outafrica%2Flaravel-harmony-modules) | v0.1.0 | Nicolas Widart | Modules for Laravel apps, written in PHP, Rust or Go |
| 2026-12-16 13:59:28 | [studiodevs/laravel-seo](https://www.nuget.org/packages/studiodevs%2Flaravel-seo) | v0.1.0 | StudioDEVS | SEO for Laravel and Filament: meta tags, Open Graph, JSON-LD, sitemap and robot… |
| 2026-12-16 14:01:54 | [wasm-php/sqlite](https://www.nuget.org/packages/wasm-php%2Fsqlite) | v0.1.0 |  | In-memory SQLite adapter powered by Wasm PHP |
| 2026-12-16 14:07:34 | [nowo-tech/document-extract-kit-bundle](https://www.nuget.org/packages/nowo-tech%2Fdocument-extract-kit-bundle) | v0.1.0 | Héctor Franco Aceituno; Nowo.… | Extracts structured data from receipts, invoices and bank statements (PDF, imag… |
| 2026-12-16 14:11:31 | [newgeode/webguard](https://www.nuget.org/packages/newgeode%2Fwebguard) | 1.0.0 | New Geode | A configurable Laravel security middleware package providing IP filtering, rate… |
| 2026-12-16 14:13:38 | [archette/form-utils](https://www.nuget.org/packages/archette%2Fform-utils) | v1.0.5 |  | Form utils for nette framework |
| 2026-12-16 14:17:12 | [rixafy/doctrine-traits](https://www.nuget.org/packages/rixafy%2Fdoctrine-traits) | v2.0.5 |  | Useful traits for Doctrine ORM |
| 2026-12-16 14:20:43 | [rixafy/monolog-discord-tracy-handler](https://www.nuget.org/packages/rixafy%2Fmonolog-discord-tracy-handler) | v2.0.1 |  | Monolog discord handler for Nette Framework with log file attachments |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
