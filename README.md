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

## Latest list — 2026-12-12 11:19 UTC

New packages created between 2026-12-12 10:22 UTC and 2026-12-12 11:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-12T11-19-31-86443Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-12 10:37:29 | [byte8/module-plenty-horizon](https://www.nuget.org/packages/byte8%2Fmodule-plenty-horizon) | 1.0.0 | Byte8 Ltd | Diagnostic snapshot, explain and knowledge services for the Byte8 PlentyONE con… |
| 2026-12-12 10:44:05 | [ekssl/sdk](https://www.nuget.org/packages/ekssl%2Fsdk) | v0.1.1 |  | PHP client for the EKSSL certificate OpenAPI |
| 2026-12-12 10:58:35 | [adachsoft/lease-lock-pdo](https://www.nuget.org/packages/adachsoft%2Flease-lock-pdo) | v0.1.0 | Arkadiusz Adach | PDO (PostgreSQL, SQLite) implementation of adachsoft/lease-lock-contracts: leas… |
| 2026-12-12 11:02:40 | [anyoauth/laravel](https://www.nuget.org/packages/anyoauth%2Flaravel) | v0.1.0 |  | AnyOAuth driver for Laravel Socialite (Google, GitHub and passwordless email). |
| 2026-12-12 11:05:12 | [adachsoft/openai-chatgpt-auth-pdo](https://www.nuget.org/packages/adachsoft%2Fopenai-chatgpt-auth-pdo) | v0.1.0 | Arkadiusz Adach | PDO (PostgreSQL, SQLite) session repository for adachsoft/openai-chatgpt-auth:… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
