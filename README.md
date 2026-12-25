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

## Latest list — 2026-12-25 17:20 UTC

New packages created between 2026-12-25 16:21 UTC and 2026-12-25 17:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-25T17-20-23-184463Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-25 16:31:04 | [xumaflux/recaptcha](https://www.nuget.org/packages/xumaflux%2Frecaptcha) | 0.1.0 | Leonardo Yanes Batista | Simple, fast, plug and play reCAPTCHA package for Laravel |
| 2026-12-25 16:32:40 | [eugene-erg/uploads](https://www.nuget.org/packages/eugene-erg%2Fuploads) | v0.2.0 |  | Resumable uploads for PSR-15 by tus 1.0: a file is kept in the same transaction… |
| 2026-12-25 16:34:06 | [bcmath-decimal/bcmath-decimal](https://www.nuget.org/packages/bcmath-decimal%2Fbcmath-decimal) | v0.1.0 |  | Decimal-style arbitrary-precision arithmetic backed by PHP BCMath |
| 2026-12-25 16:43:49 | [rhosono/cms-kit](https://www.nuget.org/packages/rhosono%2Fcms-kit) | 1.1.0 | Ryusei Hosono | Modular Bootstrap 5 CMS element and block library for Shopware 6.7 with grid an… |
| 2026-12-25 16:44:17 | [0x15f/laravel-redis-id-queue](https://www.nuget.org/packages/0x15f%2Flaravel-redis-id-queue) | v0.2.0 | Jake Casto | Binary Redis queues for Laravel with token-checked leases, Zstd or LZ4 and opti… |
| 2026-12-25 16:44:28 | [halogen/translatable](https://www.nuget.org/packages/halogen%2Ftranslatable) | v0.3.0 |  | The translation driver of a Halogen panel over spatie/laravel-translatable. |
| 2026-12-25 16:45:18 | [halogen/settings](https://www.nuget.org/packages/halogen%2Fsettings) | v0.3.0 |  | Settings pages for a Halogen panel, over spatie/laravel-settings. |
| 2026-12-25 16:45:24 | [halogen/backup](https://www.nuget.org/packages/halogen%2Fbackup) | v0.3.0 |  | The application's backups on a page of a Halogen panel, over spatie/laravel-bac… |
| 2026-12-25 16:46:59 | [halogen/health](https://www.nuget.org/packages/halogen%2Fhealth) | v0.3.0 |  | The application's health checks on a page of a Halogen panel, over spatie/larav… |
| 2026-12-25 16:47:44 | [halogen/tags](https://www.nuget.org/packages/halogen%2Ftags) | v0.3.0 |  | Spatie's tags in a Halogen panel, over spatie/laravel-tags. |
| 2026-12-25 16:47:52 | [halogen/operations](https://www.nuget.org/packages/halogen%2Foperations) | v0.3.0 |  | The application's queues, failed jobs, batches and scheduled tasks in a Halogen… |
| 2026-12-25 16:48:38 | [halogen/permissions](https://www.nuget.org/packages/halogen%2Fpermissions) | v0.3.0 |  | Roles and permissions in a Halogen panel, over spatie/laravel-permission. |
| 2026-12-25 16:50:03 | [halogen/media-library](https://www.nuget.org/packages/halogen%2Fmedia-library) | v0.3.0 |  | Spatie's media library in a Halogen panel, over spatie/laravel-medialibrary. |
| 2026-12-25 17:19:31 | [adachsoft/dns-zone-mikrotik](https://www.nuget.org/packages/adachsoft%2Fdns-zone-mikrotik) | v0.1.0 | Arkadiusz Adach | MikroTik RouterOS static DNS adapter for the provider-independent AdachSoft DNS… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
