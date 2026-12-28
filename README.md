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

## Latest list — 2026-12-28 13:23 UTC

New packages created between 2026-12-28 12:22 UTC and 2026-12-28 13:23 UTC.

[Full CSV](data/new-packagist-packages-2026-12-28T13-23-11-937247Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-28 12:42:33 | [xoops/xcf](https://www.nuget.org/packages/xoops%2Fxcf) | v1.0.0-alpha1 | XOOPS Project | XOOPS Core Foundation: database access, HTTP, service container and access cont… |
| 2026-12-28 12:53:56 | [adachsoft/project-metrics](https://www.nuget.org/packages/adachsoft%2Fproject-metrics) | v0.1.0 | Arkadiusz Adach | Extensible project metrics: runs pluggable metric providers and collects their… |
| 2026-12-28 12:57:11 | [wardia/wardia-php](https://www.nuget.org/packages/wardia%2Fwardia-php) | v1.0.0 | Ardia Kreasi | SDK PHP resmi untuk Wardia Gateway: kirim pesan WhatsApp, kelola device, kontak… |
| 2026-12-28 12:58:02 | [rinpush/rinpush-mail](https://www.nuget.org/packages/rinpush%2Frinpush-mail) | v0.1.0 |  | Official zero-dependency PHP SDK for the Rinpush transactional email API (Larav… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
