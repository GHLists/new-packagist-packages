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

## Latest list — 2026-12-31 23:19 UTC

New packages created between 2026-12-31 22:20 UTC and 2026-12-31 23:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-31T23-19-59-327533Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-31 22:22:03 | [diepxuan/laravel-simba](https://www.nuget.org/packages/diepxuan%2Flaravel-simba) | 1.8.7 | Tran Ngoc Duc | Laravel Integration With Simba |
| 2026-12-31 22:22:40 | [infrangible/m2-url-rewrite](https://www.nuget.org/packages/infrangible%2Fm2-url-rewrite) | 1.0.0 | Andreas Knollmann | Redirects old addresses with parameters, shows when redirects were last used an… |
| 2026-12-31 22:23:05 | [infrangible/m2-store-sort-order](https://www.nuget.org/packages/infrangible%2Fm2-store-sort-order) | 1.0.0 | Andreas Knollmann | Sorts websites, stores and store views in the admin by their sort order. |
| 2026-12-31 22:25:16 | [infrangible/m2-webapi-order-item-attributes](https://www.nuget.org/packages/infrangible%2Fm2-webapi-order-item-attributes) | 1.0.0 | Andreas Knollmann | Returns selected product attributes with every order item in the REST and SOAP… |
| 2026-12-31 22:25:45 | [infrangible/m2-catalog-block](https://www.nuget.org/packages/infrangible%2Fm2-catalog-block) | 1.0.0 | Andreas Knollmann | Shows CMS blocks above and below products and below the product list of categor… |
| 2026-12-31 22:28:40 | [tagcode/sdk-connect](https://www.nuget.org/packages/tagcode%2Fsdk-connect) | v1.0.0 | TAG CODE DE MÉXICO | Timbra y cancela CFDI 4.0 y Retenciones 2.0 desde PHP con la API de tag code. |
| 2026-12-31 22:28:45 | [tagcode/sdk-addendas](https://www.nuget.org/packages/tagcode%2Fsdk-addendas) | v1.0.0 | TAG CODE DE MÉXICO | Agrega a tus CFDI 4.0 la addenda de OXXO, FEMSA, Walmart, Soriana, Coppel y más… |
| 2026-12-31 22:28:53 | [tagcode/sdk-selfinvoice](https://www.nuget.org/packages/tagcode%2Fsdk-selfinvoice) | v1.0.0 | TAG CODE DE MÉXICO | Autofacturación desde PHP con la API de tag code: envía tus ventas y tus client… |
| 2026-12-31 22:29:00 | [tagcode/sdk-readcfdi](https://www.nuget.org/packages/tagcode%2Fsdk-readcfdi) | v1.0.0 | TAG CODE DE MÉXICO | Lee los XML del SAT como propiedades desde PHP: CFDI 4.0 y Retenciones 2.0 con… |
| 2026-12-31 22:29:06 | [tagcode/sdk-buildcfdi](https://www.nuget.org/packages/tagcode%2Fsdk-buildcfdi) | v1.0.0 | TAG CODE DE MÉXICO | Crea y sella los XML del SAT desde PHP, sin que el certificado salga de tu serv… |
| 2026-12-31 22:30:54 | [infrangible/m2-catalog-housekeeping](https://www.nuget.org/packages/infrangible%2Fm2-catalog-housekeeping) | 1.0.0 | Andreas Knollmann | Finds unused product images, attribute values, attributes and products, and del… |
| 2026-12-31 22:30:55 | [infrangible/m2-catalog-attribute-shipping](https://www.nuget.org/packages/infrangible%2Fm2-catalog-attribute-shipping) | 1.0.0 | Andreas Knollmann | Shipping method with prices by product attributes, for example a surcharge for… |
| 2026-12-31 22:39:12 | [infrangible/m2-import-shipment-csv](https://www.nuget.org/packages/infrangible%2Fm2-import-shipment-csv) | 1.0.0 | Andreas Knollmann | Imports shipments with tracking numbers from CSV files, for example of an ERP o… |
| 2026-12-31 22:42:40 | [freepeace13/flatdown](https://www.nuget.org/packages/freepeace13%2Fflatdown) | v0.1.0 |  | Turn flat, positionless text into structured Markdown by inferring headings, li… |
| 2026-12-31 22:43:35 | [diepxuan/laravel-catalog](https://www.nuget.org/packages/diepxuan%2Flaravel-catalog) | 5.4.6 | Tran Ngoc Duc | Catalog package for DXPanel |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
