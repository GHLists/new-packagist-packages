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

## Latest list — 2026-12-07 15:20 UTC

New packages created between 2026-12-07 14:20 UTC and 2026-12-07 15:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-07T15-20-34-89091Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-07 14:25:17 | [broker-api/broker-api](https://www.nuget.org/packages/broker-api%2Fbroker-api) | 3.0.0 |  | Broker API client |
| 2026-12-07 14:37:05 | [yveskhalil556/launchpad](https://www.nuget.org/packages/yveskhalil556%2Flaunchpad) | v1.0.0 | yveskhalil556 | A web install wizard for Laravel apps: requirements, .env, automatic database c… |
| 2026-12-07 14:45:11 | [jooservices/reporter](https://www.nuget.org/packages/jooservices%2Freporter) | v1.0.0 | Viet Vu | Framework-neutral PHP report service: definitions and lazy rows to CSV, JSONL,… |
| 2026-12-07 14:58:00 | [caoimhinjones/laravel-geometry](https://www.nuget.org/packages/caoimhinjones%2Flaravel-geometry) | v1.0.0 | Thai-Son Le; Jimmy Puckett | Wrapper over the geoPHP Class to make it integrate with Laravel better. |
| 2026-12-07 15:06:30 | [ogzcnozdmr/captcher](https://www.nuget.org/packages/ogzcnozdmr%2Fcaptcher) | v1.0.1 | Oğuzcan Özdemir | Framework-agnostic, secure image CAPTCHA generator and validator for PHP. |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
