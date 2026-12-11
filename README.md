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

## Latest list — 2026-12-11 11:22 UTC

New packages created between 2026-12-11 10:21 UTC and 2026-12-11 11:22 UTC.

[Full CSV](data/new-packagist-packages-2026-12-11T11-22-19-61169Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-11 10:31:34 | [torfs-ict/acme-bundle](https://www.nuget.org/packages/torfs-ict%2Facme-bundle) | 1.0.0 | Kristof Torfs | Automated TLS certificates for PHP and Symfony: an RFC 8555 ACME client with AR… |
| 2026-12-11 10:40:27 | [moox/support](https://www.nuget.org/packages/moox%2Fsupport) | 5.2.0 | Moox Developer | Shared model and form traits. |
| 2026-12-11 10:50:32 | [evgenidev/work-calendar](https://www.nuget.org/packages/evgenidev%2Fwork-calendar) | v3.0.0 | Ivanov Sergey; Miroshnichenko… | Fork of tochka-developers/work-calendar with Carbon 3 support |
| 2026-12-11 10:53:28 | [kalakotra/silverstripe-pageanalyzer](https://www.nuget.org/packages/kalakotra%2Fsilverstripe-pageanalyzer) | 1.0.0 |  | AI-powered page content and SEO meta analyser for SilverStripe 6.1, powered by… |
| 2026-12-11 10:57:15 | [nonini/process](https://www.nuget.org/packages/nonini%2Fprocess) | v0.6.0 | Thomas Gelf | Process-related utility classes |
| 2026-12-11 11:03:07 | [todiai/wasla](https://www.nuget.org/packages/todiai%2Fwasla) | v0.1.1 | Todi Digital Services | Send push notifications to Android (FCM), Huawei (Push Kit) and Apple (APNs) de… |
| 2026-12-11 11:03:10 | [skydiablo/mdns-responder](https://www.nuget.org/packages/skydiablo%2Fmdns-responder) | v0.1.0 | Volker von Hoeßlin | SkyMDNS — asynchronous mDNS responder (RFC 6762), DNS-SD announcements (RFC 676… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
