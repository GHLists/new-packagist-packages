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

## Latest list — 2026-12-24 16:20 UTC

New packages created between 2026-12-24 15:21 UTC and 2026-12-24 16:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-24T16-20-44-055017Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-24 15:29:40 | [apihorseracing/horse-racing-api-php](https://www.nuget.org/packages/apihorseracing%2Fhorse-racing-api-php) | v1.0.0 | APIHorseRacing.com | Official PHP client for the Horse Racing API: results, form, starting prices an… |
| 2026-12-24 15:31:00 | [harness-racing/php-sdk](https://www.nuget.org/packages/harness-racing%2Fphp-sdk) | v1.0.0 | Harness Racing API | Official PHP SDK for the Harness Racing API: trotting and pacing racecards, res… |
| 2026-12-24 15:32:58 | [alexvansteenhoven/laravel-boost-extended](https://www.nuget.org/packages/alexvansteenhoven%2Flaravel-boost-extended) | v1.0.0 | Alex van Steenhoven | Syncs subagents and commands from .ai/ to every AI agent configured in Laravel… |
| 2026-12-24 15:33:12 | [tvguideapi/php-sdk](https://www.nuget.org/packages/tvguideapi%2Fphp-sdk) | v1.0.0 | TV Guide API | PHP client for the TV Guide API: worldwide TV listings, what is on now, sport o… |
| 2026-12-24 15:35:32 | [diepxuan/laravel-catalog](https://www.nuget.org/packages/diepxuan%2Flaravel-catalog) | 3.8.0 | Tran Ngoc Duc | Catalog package for DXPanel |
| 2026-12-24 15:40:25 | [genie/eloquent-toolkit](https://www.nuget.org/packages/genie%2Feloquent-toolkit) | v1.0.0 |  | Reusable Eloquent model traits and query helpers for Laravel applications |
| 2026-12-24 15:58:03 | [rasuvaeff/idempotency](https://www.nuget.org/packages/rasuvaeff%2Fidempotency) | v0.1.0 | Victor Razuvaev | Idempotency keys for PSR-15 applications: framework-agnostic middleware with cl… |
| 2026-12-24 16:01:39 | [jenexio/cli](https://www.nuget.org/packages/jenexio%2Fcli) | v1.0.0 |  | Work on a Jenexio store's theme from your computer: pull, check, push. |
| 2026-12-24 16:02:12 | [rasuvaeff/idempotency-redis](https://www.nuget.org/packages/rasuvaeff%2Fidempotency-redis) | v0.1.0 | Victor Razuvaev | Redis storage for rasuvaeff/idempotency: atomic claims and fenced writes in Lua… |
| 2026-12-24 16:11:13 | [tady-eu/deploy](https://www.nuget.org/packages/tady-eu%2Fdeploy) | v1.0.0 |  | Blue/green Docker Compose deploy recipe for Deployer |
| 2026-12-24 16:13:57 | [astroeph/astroeph](https://www.nuget.org/packages/astroeph%2Fastroeph) | 0.1.0 | Laxman Adhikari | AstroEph ephemeris engine for PHP: planets, houses, ayanamshas, sunrise and ecl… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
