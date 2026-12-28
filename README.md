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

## Latest list — 2026-12-28 03:21 UTC

New packages created between 2026-12-28 02:21 UTC and 2026-12-28 03:21 UTC.

[Full CSV](data/new-packagist-packages-2026-12-28T03-21-51-946618Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-28 02:36:29 | [pagekitjs/studio-php](https://www.nuget.org/packages/pagekitjs%2Fstudio-php) | v0.1.0 |  | Multi-tenant, multi-theme Laravel PHP integration for Pagekit Studio (documents… |
| 2026-12-28 02:36:33 | [rootsmm/smm-api-v2](https://www.nuget.org/packages/rootsmm%2Fsmm-api-v2) | v0.1.1 | AZET LLC | PHP client for the SMM panel API v2: services, orders, status, balance, refill… |
| 2026-12-28 02:40:08 | [dynamikasolucoesweb/laravel-dois-fatores](https://www.nuget.org/packages/dynamikasolucoesweb%2Flaravel-dois-fatores) | v1.0.0 | Dynamika Soluções Web | Verificação em duas etapas para sistemas Laravel: aplicativo autenticador, e-ma… |
| 2026-12-28 02:53:09 | [mapo-89/laravel-sevdesk-api](https://www.nuget.org/packages/mapo-89%2Flaravel-sevdesk-api) | v2.0.0 | Martin Appelmann | A helpful Sevdesk API client for Laravel. |
| 2026-12-28 03:14:31 | [brasil-interface/core](https://www.nuget.org/packages/brasil-interface%2Fcore) | v1.0.0 | Pietro Bondioli | Brazilian documents, municipalities, holidays, amounts in words, Pix codes and… |
| 2026-12-28 03:14:49 | [brasil-interface/apis](https://www.nuget.org/packages/brasil-interface%2Fapis) | v1.0.0 | Pietro Bondioli | Clients for public Brazilian APIs: Banco Central time series (SGS), IBGE locali… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
