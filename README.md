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

## Latest list — 2026-12-31 09:19 UTC

New packages created between 2026-12-31 08:20 UTC and 2026-12-31 09:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-31T09-19-15-983787Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-31 08:42:12 | [mimmi20/ua-form-factor](https://www.nuget.org/packages/mimmi20%2Fua-form-factor) | 1.0.0 | Thomas Müller; Contributors | a class collection for different bits values |
| 2026-12-31 08:48:03 | [alibabacloud/push-20261118](https://www.nuget.org/packages/alibabacloud%2Fpush-20261118) | 1.0.0 | Alibaba Cloud SDK | Alibaba Cloud Push (20261118) SDK Library for PHP |
| 2026-12-31 08:48:56 | [ngocnguyen1203/text-helper](https://www.nuget.org/packages/ngocnguyen1203%2Ftext-helper) | v1.0.0 | ngocnguyen1203 | A simple PHP helper library for UTF-8 and Vietnamese text manipulation (slug, t… |
| 2026-12-31 09:04:25 | [chencongbao/tianai-captcha-php](https://www.nuget.org/packages/chencongbao%2Ftianai-captcha-php) | v1.0.0 |  | PHP captcha backend for TAC Web 1.5.6 and Laravel |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
