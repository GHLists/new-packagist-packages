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

## Latest list — 2026-12-06 23:21 UTC

New packages created between 2026-12-06 22:21 UTC and 2026-12-06 23:21 UTC.

[Full CSV](data/new-packagist-packages-2026-12-06T23-21-25-362302Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-06 22:22:27 | [floor9design/laravel-json-api-tools](https://www.nuget.org/packages/floor9design%2Flaravel-json-api-tools) | 1.0.0 | Rick Morice | An easy to use set of JSON:API tools for the Laravel framework |
| 2026-12-06 22:32:01 | [axvi/wiretap-laravel](https://www.nuget.org/packages/axvi%2Fwiretap-laravel) | v0.1.1 | axvi | Laravel event collector for Wiretap, a self-hosted application inspector and mo… |
| 2026-12-06 22:32:49 | [bangpound/sns](https://www.nuget.org/packages/bangpound%2Fsns) | v0.1.0 | Benjamin J Doherty | AWS SNS webhook integration for Symfony Webhook and RemoteEvent components |
| 2026-12-06 22:50:24 | [bangpound/bloomerang-api-client](https://www.nuget.org/packages/bangpound%2Fbloomerang-api-client) | v0.1.0 | Benjamin J Doherty | A client for the Bloomerang API. |
| 2026-12-06 23:03:42 | [arknox/arknox](https://www.nuget.org/packages/arknox%2Farknox) | v12.75.0 |  | The skeleton application for the Arknox Framework. |
| 2026-12-06 23:03:42 | [arknox/framework](https://www.nuget.org/packages/arknox%2Fframework) | v12.75.0 |  | The Arknox Framework: full-stack PHP with a native machine-code compiler, turbo… |
| 2026-12-06 23:15:51 | [fundrik/core](https://www.nuget.org/packages/fundrik%2Fcore) | v1.0.0 | Denis Yanchevskiy | Core library for the Fundrik fundraising solution |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
