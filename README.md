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

## Latest list — 2026-12-25 22:19 UTC

New packages created between 2026-12-25 21:21 UTC and 2026-12-25 22:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-25T22-19-42-211577Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-25 21:23:45 | [magna-cms/the-corporate](https://www.nuget.org/packages/magna-cms%2Fthe-corporate) | v1.0.0 | Magna Team | A multipurpose business theme for Magna Pages: a calm emerald-on-ink palette, f… |
| 2026-12-25 21:27:05 | [payzu/exchange](https://www.nuget.org/packages/payzu%2Fexchange) | 0.1.0 | PayZu | SDK oficial PHP da API PayZu Câmbio: compra de USDT, carteiras, retiradas, sald… |
| 2026-12-25 21:27:12 | [payzu/hub](https://www.nuget.org/packages/payzu%2Fhub) | 0.1.0 | PayZu | SDK oficial PHP da API PayZu Conta Hub: cobranças e saques Pix, chaves, transfe… |
| 2026-12-25 21:27:19 | [payzu/gateway](https://www.nuget.org/packages/payzu%2Fgateway) | 0.1.0 | PayZu | SDK oficial PHP da API PayZu Gateway: faturas, assinaturas, planos, clientes, c… |
| 2026-12-25 21:34:56 | [lagrichmohamed/morocco-business-kit](https://www.nuget.org/packages/lagrichmohamed%2Fmorocco-business-kit) | v0.1.0 | Mohamed Lagrich | Laravel validation and helpers for Moroccan businesses, built for Moroccan deve… |
| 2026-12-25 21:44:27 | [bytes-commerce/orgamax-php](https://www.nuget.org/packages/bytes-commerce%2Forgamax-php) | v1.0.0 | Bytes Commerce (bytes-commerc… | Modern, framework-agnostic PHP 8.3+ client for the OrgaMax Cloud OpenAPI — issu… |
| 2026-12-25 21:52:52 | [maniaba/codeigniter4-translatable](https://www.nuget.org/packages/maniaba%2Fcodeigniter4-translatable) | v1.0.0 |  | Stored content translations and deferred dataset localization for CodeIgniter 4 |
| 2026-12-25 22:13:39 | [joelbutcher/ledger](https://www.nuget.org/packages/joelbutcher%2Fledger) | v0.1.0 | Joel Butcher | Framework-agnostic, event-sourced double-entry ledger. |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
