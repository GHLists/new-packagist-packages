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

## Latest list — 2026-12-08 14:21 UTC

New packages created between 2026-12-08 13:22 UTC and 2026-12-08 14:21 UTC.

[Full CSV](data/new-packagist-packages-2026-12-08T14-21-40-445805Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-08 13:28:28 | [magento/magento-jwt-library](https://www.nuget.org/packages/magento%2Fmagento-jwt-library) | 1.0.0 | Florent Morselli; All contrib… | JWT library (web-token/jwt-library 3.4 with security fixes backported for PHP 8… |
| 2026-12-08 13:37:09 | [zarulzubir/laravel-adminer](https://www.nuget.org/packages/zarulzubir%2Flaravel-adminer) | v7.0.1 | Winnie Lin | Laravel Adminer Database Manager |
| 2026-12-08 13:53:12 | [lyranetwork/plugin-magento-embedded-hyva](https://www.nuget.org/packages/lyranetwork%2Fplugin-magento-embedded-hyva) | 1.0.0 |  | This module allows to use Lyra Embedded module with Hyvä Checkout |
| 2026-12-08 13:59:02 | [gemvc/response-contracts](https://www.nuget.org/packages/gemvc%2Fresponse-contracts) | 1.0.0 | Ali Khorsandfard | Zero-dependency PHP response and auto-documentation contracts for the GEMVC eco… |
| 2026-12-08 14:02:37 | [tobento/service-money](https://www.nuget.org/packages/tobento%2Fservice-money) | 2.0 | Tobias Strub | Money service for PHP applications. |
| 2026-12-08 14:12:20 | [lordsimal/cakephp-request-validation](https://www.nuget.org/packages/lordsimal%2Fcakephp-request-validation) | 0.1.0 | Kevin Pfeifer | Validate CakePHP request data without entities or forms |
| 2026-12-08 14:18:29 | [disify/laravel](https://www.nuget.org/packages/disify%2Flaravel) | v1.0.0 | Disify | Laravel validation rule that rejects disposable email addresses, powered by the… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
