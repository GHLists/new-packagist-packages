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

## Latest list — 2026-12-22 17:23 UTC

New packages created between 2026-12-22 16:22 UTC and 2026-12-22 17:23 UTC.

[Full CSV](data/new-packagist-packages-2026-12-22T17-23-56-079742Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-22 16:33:52 | [metalinked/laravel-mcp-undo](https://www.nuget.org/packages/metalinked%2Flaravel-mcp-undo) | v0.1.0 | Metalinked | Undo what an AI agent changed in your Laravel database through MCP. Keeps the v… |
| 2026-12-22 16:43:49 | [codersfree/ws](https://www.nuget.org/packages/codersfree%2Fws) | v1.0.0 | Giancarlos Salas | WebServices Sunat Facturación Electrónica - Perú |
| 2026-12-22 16:50:50 | [pierotto/dev-standards](https://www.nuget.org/packages/pierotto%2Fdev-standards) | 1.0.0 | Petr Gala | Shared PHP CS Fixer configuration and PHPStan rules for layered Symfony applica… |
| 2026-12-22 16:54:17 | [explicit-sql/laravel](https://www.nuget.org/packages/explicit-sql%2Flaravel) | v0.1.0 | Takuya Kurosawa | SQL-first data access library for Laravel |
| 2026-12-22 16:54:26 | [pierotto/symfony-core](https://www.nuget.org/packages/pierotto%2Fsymfony-core) | 1.0.0 | Petr Gala | Shared building blocks of layered Symfony applications: a testable clock and a… |
| 2026-12-22 16:56:20 | [skrynya/laravel-id-generator](https://www.nuget.org/packages/skrynya%2Flaravel-id-generator) | 2026.12.1 | Serhii Nekhaienko | Shared integer identifier generator contract for Laravel packages and PHP appli… |
| 2026-12-22 16:59:20 | [dept-of-scrapyard-robotics/pn532](https://www.nuget.org/packages/dept-of-scrapyard-robotics%2Fpn532) | 0.12.0 | Angel Gonzalez | Read and write NFC tags with the PN532 over SPI, I2C or its UART with scrapyard… |
| 2026-12-22 17:18:33 | [skrynya/laravel-versioning](https://www.nuget.org/packages/skrynya%2Flaravel-versioning) | 2026.12.1 | Serhii Nekhaienko | Framework-independent version validation and comparison for Semantic Versioning… |
| 2026-12-22 17:19:17 | [audunru/monolog-ntfy](https://www.nuget.org/packages/audunru%2Fmonolog-ntfy) | v1.0.0 | Audun Rundberg | Monolog handler that uses a HTTP client to send log messages to ntfy |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
