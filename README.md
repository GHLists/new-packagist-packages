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

## Latest list — 2026-12-11 14:21 UTC

New packages created between 2026-12-11 13:22 UTC and 2026-12-11 14:21 UTC.

[Full CSV](data/new-packagist-packages-2026-12-11T14-21-38-767812Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-11 13:23:22 | [itypo/snow-magic](https://www.nuget.org/packages/itypo%2Fsnow-magic) | 1.0.2 | Roland Spiersch | Elegant and customizable snowfall animations for TYPO3 websites. |
| 2026-12-11 13:25:45 | [innovination/license-guard](https://www.nuget.org/packages/innovination%2Flicense-guard) | v1.0.1 |  | Domain-bound license activation and enforcement for Laravel applications. |
| 2026-12-11 13:38:34 | [nuovacaptur/registration-roles](https://www.nuget.org/packages/nuovacaptur%2Fregistration-roles) | v1.0.0 |  | Allow users to select approved public groups during registration and in account… |
| 2026-12-11 13:42:56 | [cobrancas/core](https://www.nuget.org/packages/cobrancas%2Fcore) | v0.1.1 | Paulo Coura | Cobrança avulsa por Pix e boleto para Laravel (Asaas), com webhooks idempotente… |
| 2026-12-11 13:42:56 | [cobrancas/filament](https://www.nuget.org/packages/cobrancas%2Ffilament) | v0.1.1 | Paulo Coura | Plugin Filament para o cobrancas/core: cobranças, clientes e webhooks. |
| 2026-12-11 13:49:28 | [nonini/log](https://www.nuget.org/packages/nonini%2Flog) | v0.12.0 | Thomas Gelf | Lightweight PSR-3 compatible logger |
| 2026-12-11 14:18:51 | [pdir/contao-anonymizer-bundle](https://www.nuget.org/packages/pdir%2Fcontao-anonymizer-bundle) | 1.0.0 | pdir GmbH | Anonymisiert personenbezogene Daten einer Contao-Datenbank in Entwicklungsumgeb… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
