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

## Latest list — 2026-12-17 05:20 UTC

New packages created between 2026-12-17 04:20 UTC and 2026-12-17 05:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-17T05-20-18-232616Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-17 04:44:51 | [adachsoft/codegen-openapi-from-model](https://www.nuget.org/packages/adachsoft%2Fcodegen-openapi-from-model) | v0.1.0 | Arkadiusz Adach | Generate an OpenAPI document from domain and API model definitions. |
| 2026-12-17 04:50:37 | [adachsoft/codegen-symfony-http](https://www.nuget.org/packages/adachsoft%2Fcodegen-symfony-http) | v0.1.0 | Arkadiusz Adach | A codegen-core source that generates Symfony HTTP application files from API an… |
| 2026-12-17 05:06:16 | [adachsoft/codegen-php-crud](https://www.nuget.org/packages/adachsoft%2Fcodegen-php-crud) | v0.1.0 | Arkadiusz Adach | A code generation source that plans manifest-tracked PHP CRUD packages from val… |
| 2026-12-17 05:10:03 | [hightman/xunsearch2](https://www.nuget.org/packages/hightman%2Fxunsearch2) | v0.1.0 |  | PHP HTTP SDK and CLI tools for xunsearch2 |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
