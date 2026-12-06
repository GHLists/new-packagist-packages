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

## Latest list — 2026-12-06 21:21 UTC

New packages created between 2026-12-06 20:20 UTC and 2026-12-06 21:21 UTC.

[Full CSV](data/new-packagist-packages-2026-12-06T21-21-41-61692Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-06 20:26:09 | [dazza-dev/sifen-xml-generator](https://www.nuget.org/packages/dazza-dev%2Fsifen-xml-generator) | v1.0.0 | Andres Daza | Paquete para generar el XML de los documentos electrónicos (Factura, Autofactur… |
| 2026-12-06 20:26:10 | [dazza-dev/sifen-sender](https://www.nuget.org/packages/dazza-dev%2Fsifen-sender) | v1.0.0 | Andres Daza | Paquete para enviar documentos electrónicos y eventos a los web services del SI… |
| 2026-12-06 20:26:10 | [dazza-dev/sifen-signer](https://www.nuget.org/packages/dazza-dev%2Fsifen-signer) | v1.0.0 | Andres Daza | Paquete para firmar documentos electrónicos y eventos del SIFEN (Paraguay) con… |
| 2026-12-06 20:26:11 | [dazza-dev/sifen-kude](https://www.nuget.org/packages/dazza-dev%2Fsifen-kude) | v1.0.0 | Andres Daza | Paquete para generar el KuDE (representación gráfica en PDF con código QR) de l… |
| 2026-12-06 20:36:55 | [dazza-dev/sifen-py](https://www.nuget.org/packages/dazza-dev%2Fsifen-py) | v1.0.0 | Andres Daza | Paquete para generar, firmar y enviar documentos electrónicos (Factura, Autofac… |
| 2026-12-06 20:37:29 | [dazza-dev/laravel-sifen-py](https://www.nuget.org/packages/dazza-dev%2Flaravel-sifen-py) | v1.0.0 | Andres Daza | Paquete Laravel para facturación electrónica SIFEN (Paraguay). |
| 2026-12-06 20:40:29 | [timezhero/filament-email-previews](https://www.nuget.org/packages/timezhero%2Ffilament-email-previews) | v1.0.0 | TimeZHero | Preview every mailable of a Laravel app from a Filament panel |
| 2026-12-06 20:44:51 | [donsoft/connect](https://www.nuget.org/packages/donsoft%2Fconnect) | 1.0.1 |  | Donsoft Connect server SDK: public REST API client, webhook signature check, id… |
| 2026-12-06 21:08:13 | [nandordudas/result-php](https://www.nuget.org/packages/nandordudas%2Fresult-php) | v1.0.0 | Nandor Dudas | Typed Result<T, E> for PHP 8.5: generator do-notation, #[\NoDiscard], enum and… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
