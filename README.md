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

## Latest list — 2026-11-28 20:19 UTC

New packages created between 2026-11-28 19:21 UTC and 2026-11-28 20:19 UTC.

[Full CSV](data/new-packagist-packages-2026-11-28T20-19-56-395839Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-11-28 19:36:40 | [php-io-extensions/avkit](https://www.nuget.org/packages/php-io-extensions%2Favkit) | v0.11.3 | Project Saturn Studios, LLC | 1:1 PHP bindings of AVFoundation, AVFAudio, AVKit, CoreMedia and CoreVideo, as… |
| 2026-11-28 19:41:27 | [bitshost/upmvc-jobs-pack](https://www.nuget.org/packages/bitshost%2Fupmvc-jobs-pack) | v0.1.0 | Adrian D | Lightweight DB-backed background jobs & cron worker pack for upMVC (works stand… |
| 2026-11-28 19:41:31 | [bitshost/upmvc-files-pack](https://www.nuget.org/packages/bitshost%2Fupmvc-files-pack) | v0.1.0 | Adrian D | Private file storage, MIME/size validation, and HMAC signed downloads for upMVC… |
| 2026-11-28 19:41:43 | [jovian/venusian-avkit](https://www.nuget.org/packages/jovian%2Fvenusian-avkit) | 0.11.3 | Angel Gonzalez | A media player for Venusian on AVFoundation and AVKit: an AVPlayer shown in an… |
| 2026-11-28 19:42:59 | [stijnhau/messaging-bundle](https://www.nuget.org/packages/stijnhau%2Fmessaging-bundle) | v0.1.0 |  | Private messages between users for Symfony apps: inbox, sent box, read state, p… |
| 2026-11-28 19:55:17 | [medicoassassino/laravel-bale-wallet](https://www.nuget.org/packages/medicoassassino%2Flaravel-bale-wallet) | v1.0.0 |  | Laravel 12+ package for Bale Messenger E-Wallet & In-App Payments (sendInvoice,… |
| 2026-11-28 20:11:31 | [tracewick/psr-15](https://www.nuget.org/packages/tracewick%2Fpsr-15) | v1.0.0-rc.1 |  | PSR-15 middleware for profiling PHP HTTP requests with Tracewick. |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
