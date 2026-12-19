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

## Latest list — 2026-12-19 17:19 UTC

New packages created between 2026-12-19 16:19 UTC and 2026-12-19 17:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-19T17-19-20-623781Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-19 16:21:42 | [zeuscms/zeus-whmcs-module](https://www.nuget.org/packages/zeuscms%2Fzeus-whmcs-module) | v1.0.0 |  | Official WHMCS provisioning server module for the Zeus IPTV & OTT Panel Reselle… |
| 2026-12-19 16:24:26 | [simplesent/laravel](https://www.nuget.org/packages/simplesent%2Flaravel) | v0.1.0 |  | SimpleSent mail driver, facade and webhooks for Laravel |
| 2026-12-19 16:31:16 | [jtargosz/laravel-wrapped](https://www.nuget.org/packages/jtargosz%2Flaravel-wrapped) | v0.1.1 | Jarosław Targosz | Your Laravel project's year in review: commits, rhythm, AI pair programming, La… |
| 2026-12-19 16:32:58 | [simplesent/simplesent-php](https://www.nuget.org/packages/simplesent%2Fsimplesent-php) | v0.1.0 |  | SimpleSent PHP SDK: send email, manage domains, verify webhooks |
| 2026-12-19 16:36:49 | [fkrzski/php-tricky-api-sdk](https://www.nuget.org/packages/fkrzski%2Fphp-tricky-api-sdk) | 0.1.0 | Filip Krzyżanowski | Framework-agnostic PHP client for the Dead by Daylight game data API at dbd.tri… |
| 2026-12-19 16:48:35 | [oxigen/oxigen-auth](https://www.nuget.org/packages/oxigen%2Foxigen-auth) | v0.1.1 |  | Oxigen Auth for PHP servers: sign-in, token validation, machine tokens and the… |
| 2026-12-19 16:48:45 | [microscrap/scrapyard-ftdi](https://www.nuget.org/packages/microscrap%2Fscrapyard-ftdi) | 0.12.0 | Angel Gonzalez | FTDI connection drivers for the ScrapyardIO GPIO framework: I2C, SPI and digita… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
