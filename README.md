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

## Latest list — 2026-11-29 17:21 UTC

New packages created between 2026-11-29 16:21 UTC and 2026-11-29 17:21 UTC.

[Full CSV](data/new-packagist-packages-2026-11-29T17-21-20-598472Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-11-29 16:21:20 | [floor9design/laravel-json-api-exceptions](https://www.nuget.org/packages/floor9design%2Flaravel-json-api-exceptions) | 1.0.0 | Rick Morice | A set of classes that allow for creating JSON API compliant objects |
| 2026-11-29 16:33:30 | [kaio-souza/calculadora-cbs-ibs-php](https://www.nuget.org/packages/kaio-souza%2Fcalculadora-cbs-ibs-php) | v0.1.0 | Kaio Souza | Calculadora da Reforma Tributária (CBS, IBS e Imposto Seletivo) em PHP puro: re… |
| 2026-11-29 16:54:26 | [esoul-cz/laravel-ai-connector](https://www.nuget.org/packages/esoul-cz%2Flaravel-ai-connector) | 0.1.0 |  | The OAuth 2.1 and MCP protocol layer of the eSoul AI connector for Laravel: dis… |
| 2026-11-29 16:58:36 | [clavia-auth/clavia-php](https://www.nuget.org/packages/clavia-auth%2Fclavia-php) | v0.1.0 | Julien Guittard | The Clavia SDK for PHP: access token checks for APIs, sign-in for applications… |
| 2026-11-29 17:16:56 | [alibabacloud/qwenb2bchat-20261127](https://www.nuget.org/packages/alibabacloud%2Fqwenb2bchat-20261127) | 1.0.0 | Alibaba Cloud SDK | Alibaba Cloud QwenB2BChat (20261127) SDK Library for PHP |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
