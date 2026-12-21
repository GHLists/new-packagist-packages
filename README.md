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

## Latest list — 2026-12-21 02:20 UTC

New packages created between 2026-12-21 01:20 UTC and 2026-12-21 02:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-21T02-20-54-601607Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-21 01:20:47 | [cyanrock/laravel-horizon-cli](https://www.nuget.org/packages/cyanrock%2Flaravel-horizon-cli) | v1.0.0 | 青石 | k9s-style terminal UI for Laravel Horizon. |
| 2026-12-21 01:27:04 | [afiqiqmal/malaysia-statutory](https://www.nuget.org/packages/afiqiqmal%2Fmalaysia-statutory) | v1.0.0 | Hafiq | Malaysian payroll contributions in PHP: EPF (KWSP), SOCSO (PERKESO), EIS (SIP),… |
| 2026-12-21 01:28:10 | [php-io-extensions/pixman](https://www.nuget.org/packages/php-io-extensions%2Fpixman) | 0.12.0 | Project Saturn Studios, LLC | 1:1 PHP bindings of the system's pixman (0.42.2 or newer), the pixel-manipulati… |
| 2026-12-21 01:37:18 | [vber/sdk](https://www.nuget.org/packages/vber%2Fsdk) | 0.1.2 | vber.ai | Official PHP SDK for the vber.ai API: chat, embeddings, images, audio, video an… |
| 2026-12-21 01:44:26 | [php-io-extensions/cairo](https://www.nuget.org/packages/php-io-extensions%2Fcairo) | v0.12.0 | Project Saturn Studios, LLC | 1:1 PHP bindings for the system cairo graphics library (1.18.0 or newer) |
| 2026-12-21 01:47:13 | [afiqiqmal/sentry-pii-redactor](https://www.nuget.org/packages/afiqiqmal%2Fsentry-pii-redactor) | v1.0.0 | Hafiq | Removes personal data and secrets from Sentry events, breadcrumbs, spans, logs… |
| 2026-12-21 02:11:36 | [afiqiqmal/laravel-signed-failed-jobs](https://www.nuget.org/packages/afiqiqmal%2Flaravel-signed-failed-jobs) | v1.0.0 | Hafiq | Signs Laravel's failed jobs, so a payload planted or changed in the failed_jobs… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
