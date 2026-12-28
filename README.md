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

## Latest list — 2026-12-28 18:19 UTC

New packages created between 2026-12-28 17:23 UTC and 2026-12-28 18:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-28T18-19-05-700022Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-28 17:26:15 | [f4llenz/laravel-lazy-session](https://www.nuget.org/packages/f4llenz%2Flaravel-lazy-session) | v0.1.0 | F4llen | A database session driver for Laravel that does not write unchanged sessions |
| 2026-12-28 17:40:51 | [lockinspector/scanner](https://www.nuget.org/packages/lockinspector%2Fscanner) | v0.1.0 |  | Checks composer.lock for risky packages before a Laravel app ships. |
| 2026-12-28 17:45:56 | [testflake/phpunit](https://www.nuget.org/packages/testflake%2Fphpunit) | v0.1.0 | WeCodePixels | TestFlake client for PHPUnit: balances shards by recorded test duration. |
| 2026-12-28 17:46:09 | [mangati/social-login](https://www.nuget.org/packages/mangati%2Fsocial-login) | v0.1.0 | Rogério Lino | Login com o Google para aplicações Symfony, com OpenID Connect e PKCE |
| 2026-12-28 17:50:51 | [masterfermin02/laravel-vici-api](https://www.nuget.org/packages/masterfermin02%2Flaravel-vici-api) | 1.0.0 | Fermin Perdomo | Laravel package for the VICIdial Agent API and Non-Agent (admin) API: multiple… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
