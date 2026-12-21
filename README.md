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

## Latest list — 2026-12-21 18:20 UTC

New packages created between 2026-12-21 17:23 UTC and 2026-12-21 18:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-21T18-20-08-280067Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-21 17:26:09 | [bearsoup/bearsoup-php](https://www.nuget.org/packages/bearsoup%2Fbearsoup-php) | v0.1.0 | Bearsoup | The Bearsoup library for your PHP server: call the API, check webhooks and sign… |
| 2026-12-21 17:31:53 | [dancasdev/schema-validator](https://www.nuget.org/packages/dancasdev%2Fschema-validator) | v1.0.0 | Daniel Castillo | Declarative schema validator and payload sanitizer for PHP with zero dependenci… |
| 2026-12-21 17:34:22 | [zhylon/badges-laravel](https://www.nuget.org/packages/zhylon%2Fbadges-laravel) | v1.0.0 | Toby Maxham | Push live values from your Laravel app to Zhylon Badges for your GitHub READMEs. |
| 2026-12-21 17:40:47 | [sdk-generator/sdk-client](https://www.nuget.org/packages/sdk-generator%2Fsdk-client) | v0.1.0 | David Moreno Falero | A PHP HTTP client with native cURL, independent request and response formats, a… |
| 2026-12-21 17:47:06 | [skrynya/laravel-backup-restore](https://www.nuget.org/packages/skrynya%2Flaravel-backup-restore) | 2026.12.1 | Serhii Nekhaienko | Streaming archive primitives for Laravel backup and Restore. |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
