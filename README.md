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

## Latest list — 2026-12-18 02:20 UTC

New packages created between 2026-12-18 01:21 UTC and 2026-12-18 02:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-18T02-20-53-146532Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-18 01:31:54 | [adachsoft/codegen-openapi-tool](https://www.nuget.org/packages/adachsoft%2Fcodegen-openapi-tool) | v0.2.1 | Arkadiusz Adach | A codegen-core source that generates AI tools from OpenAPI SDKs. |
| 2026-12-18 01:35:30 | [yii2-extensions/app-base](https://www.nuget.org/packages/yii2-extensions%2Fapp-base) | 0.1.0 | Wilmer Arambula | Shared Yii2 scaffold with standalone actions, authentication, RBAC, mail, views… |
| 2026-12-18 01:35:30 | [yii2-framework/starter](https://www.nuget.org/packages/yii2-framework%2Fstarter) | 0.1.0 | Wilmer Arambula | Shared Yii2 scaffold with standalone actions, authentication, RBAC, mail, views… |
| 2026-12-18 01:42:52 | [yii2-extensions/template](https://www.nuget.org/packages/yii2-extensions%2Ftemplate) | 0.1.0 |  | Frontend layers for applications built from yii2-framework/starter: Bootstrap 6… |
| 2026-12-18 01:42:52 | [yii2-framework/starter-bootstrap](https://www.nuget.org/packages/yii2-framework%2Fstarter-bootstrap) | 0.1.0 |  | Frontend layers for applications built from yii2-framework/starter: Bootstrap 6… |
| 2026-12-18 01:42:52 | [yii2-framework/starter-frontend](https://www.nuget.org/packages/yii2-framework%2Fstarter-frontend) | 0.1.0 |  | Frontend layers for applications built from yii2-framework/starter: Bootstrap 6… |
| 2026-12-18 01:46:12 | [yii2-framework/starter-runtime](https://www.nuget.org/packages/yii2-framework%2Fstarter-runtime) | 0.1.1 |  | Runtime layers for applications built from yii2-framework/starter: Apache, ngin… |
| 2026-12-18 01:52:50 | [full-scale-teams/dingo-api](https://www.nuget.org/packages/full-scale-teams%2Fdingo-api) | v4.7.1.1 | Jason Lewis; Max Snow; Full S… | A RESTful API package for the Laravel and Lumen frameworks. Patched fork of api… |
| 2026-12-18 01:52:53 | [full-scale-teams/phpspreadsheet](https://www.nuget.org/packages/full-scale-teams%2Fphpspreadsheet) | 1.30.0.1 | Maarten Balliauw; Mark Baker;… | PHPSpreadsheet - Read, Create and Write Spreadsheet documents in PHP - Spreadsh… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
