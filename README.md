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

## Latest list — 2026-12-13 16:19 UTC

New packages created between 2026-12-13 15:20 UTC and 2026-12-13 16:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-13T16-19-56-446402Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-13 15:26:45 | [pelso/openapi-validator-bundle](https://www.nuget.org/packages/pelso%2Fopenapi-validator-bundle) | 4.0.0 | Kornel Balatoni | Validate Symfony HTTP requests against OpenAPI definitions using PHP attributes… |
| 2026-12-13 15:34:44 | [lucifer07/zro-message-laravel](https://www.nuget.org/packages/lucifer07%2Fzro-message-laravel) | v0.1.0 |  | Production-grade Laravel Queue driver and native ZROv1 PHP SDK for zromessage,… |
| 2026-12-13 15:38:35 | [phramecms/logging](https://www.nuget.org/packages/phramecms%2Flogging) | v0.3.0 |  | Structured Monolog-backed operational logging, secret redaction, sinks, and mul… |
| 2026-12-13 15:39:37 | [kawausosdk/sdk](https://www.nuget.org/packages/kawausosdk%2Fsdk) | v0.2.0 |  | Official zero-dependency PHP SDK for the Kawauso non-custodial privacy payment… |
| 2026-12-13 15:57:29 | [barbieswimcrew/symfony-toolbar-github-actions](https://www.nuget.org/packages/barbieswimcrew%2Fsymfony-toolbar-github-actions) | v1.0.1 | Barbieswimcrew | Symfony Web Debug Toolbar / Profiler panel that shows GitHub Actions status for… |
| 2026-12-13 16:04:47 | [webware/webware-traccio-async](https://www.nuget.org/packages/webware%2Fwebware-traccio-async) | 1.0.0-alpha.2 | Joey Smith | Traccio debug bar for applications running on the TrueAsync server, where Tracy… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
