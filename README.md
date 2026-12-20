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

## Latest list — 2026-12-20 15:19 UTC

New packages created between 2026-12-20 14:19 UTC and 2026-12-20 15:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-20T15-19-26-478292Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-20 14:31:01 | [vnrlabs/identity](https://www.nuget.org/packages/vnrlabs%2Fidentity) | v1.0.0 |  | Provider-backed authentication and scoped identity for Laravel. |
| 2026-12-20 14:40:11 | [netparamad/tool-promptpay](https://www.nuget.org/packages/netparamad%2Ftool-promptpay) | v0.2.0 |  | PromptPay QR — zero-dependency payload library for Thai QR Payment (PHP) |
| 2026-12-20 14:45:11 | [aeo-inspector/wp-cli-orphans](https://www.nuget.org/packages/aeo-inspector%2Fwp-cli-orphans) | v1.0.0 | Orion CMD LLC | Find published WordPress service and location pages missing incoming links in o… |
| 2026-12-20 14:46:03 | [fita-sh/fita](https://www.nuget.org/packages/fita-sh%2Ffita) | v0.1.0 | Fita | The Fita SDK for PHP: logs, errors, metrics, Analytics and Flags, with no depen… |
| 2026-12-20 14:46:06 | [fita-sh/fita-tracing](https://www.nuget.org/packages/fita-sh%2Ffita-tracing) | v0.1.0 | Fita | Traces for the Fita SDK for PHP, through OpenTelemetry. |
| 2026-12-20 14:47:44 | [vnrlabs/access-control](https://www.nuget.org/packages/vnrlabs%2Faccess-control) | v1.0.0 |  | Native Laravel role and permission management for Beehive. |
| 2026-12-20 14:48:01 | [panoptid/argus-php](https://www.nuget.org/packages/panoptid%2Fargus-php) | v1.0.0 |  | Official PHP SDK for PanoptID Argus - privacy-first antifraud for OTP and login… |
| 2026-12-20 14:52:41 | [vnrlabs/user-management](https://www.nuget.org/packages/vnrlabs%2Fuser-management) | v1.0.0 |  | Local account and credential management for Laravel. |
| 2026-12-20 14:59:07 | [tkotosz/phpstan-extra-rules](https://www.nuget.org/packages/tkotosz%2Fphpstan-extra-rules) | 0.1.0 |  | PHPStan rules the strict rules don't have: value objects compared with equals()… |
| 2026-12-20 15:10:27 | [vnrlabs/ui-shell](https://www.nuget.org/packages/vnrlabs%2Fui-shell) | v1.0.0 |  | Shared Laravel Blade shell for Beehive applications. |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
