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

## Latest list — 2026-12-01 09:21 UTC

New packages created between 2026-12-01 08:21 UTC and 2026-12-01 09:21 UTC.

[Full CSV](data/new-packagist-packages-2026-12-01T09-21-27-134553Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-01 08:26:25 | [hungqd/envseal-laravel](https://www.nuget.org/packages/hungqd%2Fenvseal-laravel) | v0.1.1 |  | Tích hợp Unica EnvSeal với config cache của Laravel 13 |
| 2026-12-01 08:29:59 | [wrdev/atol-v5-client](https://www.nuget.org/packages/wrdev%2Fatol-v5-client) | 1.0.0 | Vlad G. | ATOL Online API V5 client for PHP |
| 2026-12-01 08:31:19 | [gardeshpay/sdk](https://www.nuget.org/packages/gardeshpay%2Fsdk) | v0.1.1 | GardeshPay | Official PHP SDK for the GardeshPay Merchant API. |
| 2026-12-01 08:35:37 | [relay-php/relay](https://www.nuget.org/packages/relay-php%2Frelay) | v1.2.0 |  | Framework-agnostic, production-ready LLM gateway client for PHP — Chinese provi… |
| 2026-12-01 08:51:28 | [cleq/cleq-php](https://www.nuget.org/packages/cleq%2Fcleq-php) | 0.1.0 |  | PHP client for the CLEQ ingest gateway, with a Monolog handler and Laravel inte… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
