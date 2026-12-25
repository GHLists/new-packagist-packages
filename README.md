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

## Latest list — 2026-12-25 11:21 UTC

New packages created between 2026-12-25 10:21 UTC and 2026-12-25 11:21 UTC.

[Full CSV](data/new-packagist-packages-2026-12-25T11-21-59-853632Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-25 10:28:07 | [letswebtech/relaysms](https://www.nuget.org/packages/letswebtech%2Frelaysms) | v0.1.0 | Kashif Ahmed Siddiqui | Laravel client for the RelaySMS API. Send OTP and transactional SMS through you… |
| 2026-12-25 10:30:26 | [voidagency/void_admin_2fa](https://www.nuget.org/packages/voidagency%2Fvoid_admin_2fa) | 1.0.0-beta1 |  | Mandatory two-factor authentication (TOTP) for chosen roles, on top of the TFA… |
| 2026-12-25 10:50:18 | [suprsonic/youtube-downloader](https://www.nuget.org/packages/suprsonic%2Fyoutube-downloader) | v0.1.0 | Suprsonic | Download YouTube videos in PHP and Laravel, also from servers that get "Sign in… |
| 2026-12-25 10:56:31 | [phpsoftbox/metrics](https://www.nuget.org/packages/phpsoftbox%2Fmetrics) | v1.0.0 | Anton K. | PHP metrics with counters, gauges, histograms and optional Prometheus and Influ… |
| 2026-12-25 11:04:55 | [w3code/w3c-pagebuilder](https://www.nuget.org/packages/w3code%2Fw3c-pagebuilder) | v14.0.1 | Mehdi Guermazi | Page Builder - Palette of content elements for the page and preview modules: dr… |
| 2026-12-25 11:16:48 | [maduser/aldente-php](https://www.nuget.org/packages/maduser%2Faldente-php) | v0.4.0 |  | AlDente visual workflow runtime and Laravel integration |
| 2026-12-25 11:17:38 | [shreetechnology/laravel-admin-tables](https://www.nuget.org/packages/shreetechnology%2Flaravel-admin-tables) | v0.2.0 |  | Filters, totals, exports and row actions for server-side admin tables (Yajra +… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
