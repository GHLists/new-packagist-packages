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

## Latest list — 2026-12-07 20:21 UTC

New packages created between 2026-12-07 18:21 UTC and 2026-12-07 20:21 UTC.

[Full CSV](data/new-packagist-packages-2026-12-07T20-21-35-349813Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-07 18:30:50 | [ivmia/totp](https://www.nuget.org/packages/ivmia%2Ftotp) | v1.1.0 | Ivmia Teknoloji | Time-based one-time passwords (RFC 6238) in one file, no dependencies. |
| 2026-12-07 18:51:57 | [mjkhajeh/wp-updater](https://www.nuget.org/packages/mjkhajeh%2Fwp-updater) | v1.2.0.0 | MohammadJafar Khajeh | A lightweight WordPress library for checking plugin and theme updates from a co… |
| 2026-12-07 18:55:54 | [ondrejmirtes/nightwatch-bundle](https://www.nuget.org/packages/ondrejmirtes%2Fnightwatch-bundle) | 0.1.0 | Ondřej Mirtes | Laravel Nightwatch monitoring for Symfony applications: requests, commands, que… |
| 2026-12-07 18:59:00 | [adt/docker-binaries](https://www.nuget.org/packages/adt%2Fdocker-binaries) | v4.0.0 | Apps Dev Team | Binaries executing commands in docker containers |
| 2026-12-07 19:10:27 | [dpezer/silverstripe-site-health](https://www.nuget.org/packages/dpezer%2Fsilverstripe-site-health) | 1.0.0 | Darjan Pezer | Site Health screen for Silverstripe CMS 6: status checks with a health score an… |
| 2026-12-07 19:18:35 | [assetfeed/drupal-ai-detector](https://www.nuget.org/packages/assetfeed%2Fdrupal-ai-detector) | v0.1.0 |  | A CKEditor 5 button for Drupal that checks the text for AI-written passages wit… |
| 2026-12-07 19:18:35 | [assetfeed/kirby-ai-detector](https://www.nuget.org/packages/assetfeed%2Fkirby-ai-detector) | v0.1.0 |  | Check for AI writing in the Kirby Panel with the AssetFeed AI content detector.… |
| 2026-12-07 19:18:35 | [assetfeed/statamic-ai-detector](https://www.nuget.org/packages/assetfeed%2Fstatamic-ai-detector) | v0.1.0 |  | A Check for AI writing button in the Statamic Bard toolbar. Marks likely AI-wri… |
| 2026-12-07 19:23:49 | [janrikv/backlane](https://www.nuget.org/packages/janrikv%2Fbacklane) | v1.0.0 |  | A dependency-free WordPress background job queue. |
| 2026-12-07 19:45:46 | [nubos/starterkit](https://www.nuget.org/packages/nubos%2Fstarterkit) | v1.85.0 |  | A Laravel starter kit for multi-tenant business applications. Start with teams,… |
| 2026-12-07 19:48:03 | [gembaticket/sdk](https://www.nuget.org/packages/gembaticket%2Fsdk) | v1.0.0 | GEMBA EOOD | GembaTicket Catalog API for PHP — events, categories, places and the feed, with… |
| 2026-12-07 19:59:09 | [kinetis/event-sourcing](https://www.nuget.org/packages/kinetis%2Fevent-sourcing) | v1.0.0 | Alon Noy | Event-sourced aggregates for Kinetis: an EventSauce message and aggregate repos… |
| 2026-12-07 20:04:48 | [kabinet/rbac](https://www.nuget.org/packages/kabinet%2Frbac) | v0.1.0 |  | Roles and permissions for kabinet: permissions made from the panel's resources,… |
| 2026-12-07 20:04:53 | [kabinet/audit](https://www.nuget.org/packages/kabinet%2Faudit) | v0.1.0 |  | Audit log for kabinet: who changed which record, when and what, on the core's p… |
| 2026-12-07 20:05:17 | [kabinet/rbac-laravel](https://www.nuget.org/packages/kabinet%2Frbac-laravel) | v0.1.0 |  | kabinet/rbac on Laravel: roles in the app's database, the roles and admins reso… |
| 2026-12-07 20:05:22 | [kabinet/audit-laravel](https://www.nuget.org/packages/kabinet%2Faudit-laravel) | v0.1.0 |  | kabinet/audit on Laravel: its events in the app's database, through the query b… |
| 2026-12-07 20:18:51 | [mattsqd/drupal-env-lando](https://www.nuget.org/packages/mattsqd%2Fdrupal-env-lando) | 3.0.0 | mattsqd | Use Lando with the Drupal Env project. |
| 2026-12-07 20:20:44 | [mattsqd/drupal-env-ddev](https://www.nuget.org/packages/mattsqd%2Fdrupal-env-ddev) | 3.0.0 | mattsqd | Use DDEV with the Drupal Env project. |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
