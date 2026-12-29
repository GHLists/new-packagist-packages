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

## Latest list — 2026-12-29 20:20 UTC

New packages created between 2026-12-29 19:21 UTC and 2026-12-29 20:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-29T20-20-21-774664Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-29 19:22:25 | [versatecnologiaoficial/versa-bot-sdk](https://www.nuget.org/packages/versatecnologiaoficial%2Fversa-bot-sdk) | v1.0.0 |  | SDK do Versa Bot para Laravel: disparo de templates, início de conversas e cons… |
| 2026-12-29 19:22:42 | [diepxuan/laravel-catalog](https://www.nuget.org/packages/diepxuan%2Flaravel-catalog) | 4.2.0 | Tran Ngoc Duc | Catalog package for DXPanel |
| 2026-12-29 19:29:48 | [maatify/php-event-logging](https://www.nuget.org/packages/maatify%2Fphp-event-logging) | v1.0.0-rc.1 | Maatify | Records audit, access, security, behavior, diagnostics and delivery events in i… |
| 2026-12-29 19:47:17 | [maatify/php-verification](https://www.nuget.org/packages/maatify%2Fphp-verification) | v1.0.0-rc.1 | Maatify | One-time verification flows (OTP and tokens) on a generic actor model, enforced… |
| 2026-12-29 19:57:31 | [greenter/cpe](https://www.nuget.org/packages/greenter%2Fcpe) | v6.0.0-beta.1 | Giancarlos Salas | Genera, firma y envía comprobantes electrónicos a SUNAT con una sola clase |
| 2026-12-29 19:57:32 | [greenter/totals](https://www.nuget.org/packages/greenter%2Ftotals) | v6.0.0-beta.1 | Giancarlos Salas | Calcula los importes e impuestos de facturas, boletas y notas electrónicas |
| 2026-12-29 19:57:32 | [greenter/xml-utils](https://www.nuget.org/packages/greenter%2Fxml-utils) | v6.0.0-beta.1 | Giancarlos Salas | Utilidades XML (UBL) compartidas por los paquetes de Greenter - Facturación Ele… |
| 2026-12-29 20:05:51 | [solophp/auth](https://www.nuget.org/packages/solophp%2Fauth) | v0.1.0 | Vitaliy Olos | The parts of a sign-in: password checks, attempt limits, server-side sessions a… |
| 2026-12-29 20:09:03 | [atom-fm/yii1](https://www.nuget.org/packages/atom-fm%2Fyii1) | v0.1.0 |  | Atom Pages, View, Components and Client for Yii 1.1 |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
