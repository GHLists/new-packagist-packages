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

## Latest list — 2026-11-28 21:20 UTC

New packages created between 2026-11-28 20:19 UTC and 2026-11-28 21:20 UTC.

[Full CSV](data/new-packagist-packages-2026-11-28T21-20-59-591817Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-11-28 20:22:43 | [stijnhau/moderation-bundle](https://www.nuget.org/packages/stijnhau%2Fmoderation-bundle) | v0.1.1 |  | User moderation for Symfony apps: temporary or permanent bans and mutes with re… |
| 2026-11-28 20:28:58 | [atom-fm/client](https://www.nuget.org/packages/atom-fm%2Fclient) | v0.1.0 |  | Standalone Atom browser runtime for server-rendered HTML |
| 2026-11-28 20:38:29 | [padam87/image-filter-bundle](https://www.nuget.org/packages/padam87%2Fimage-filter-bundle) | v0.1.1 | Adam Prager | Image presets (thumbnails, previews, pages of PDFs) generated on upload through… |
| 2026-11-28 20:59:33 | [bitshost/upmvc-psr-bridge](https://www.nuget.org/packages/bitshost%2Fupmvc-psr-bridge) | v0.1.0 | Adrian D | Optional PSR-7, PSR-15, and PSR-17 bridge pack for upMVC — run external PSR-15… |
| 2026-11-28 21:08:15 | [jaizendra-netizen/campaign-roi-report](https://www.nuget.org/packages/jaizendra-netizen%2Fcampaign-roi-report) | v1.0.0 | OneGTMLab | PHP CLI and library: spend against revenue per campaign from a CSV, with ROI, R… |
| 2026-11-28 21:08:27 | [jaizendra-netizen/nurture-gap-finder](https://www.nuget.org/packages/jaizendra-netizen%2Fnurture-gap-finder) | v1.0.0 | OneGTMLab | PHP CLI and library: list leads whose last touch is older than the gap you allo… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
