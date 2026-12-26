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

## Latest list — 2026-12-26 13:23 UTC

New packages created between 2026-12-26 12:23 UTC and 2026-12-26 13:23 UTC.

[Full CSV](data/new-packagist-packages-2026-12-26T13-23-35-825302Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-26 12:41:33 | [g1fef/laravel-password-policy](https://www.nuget.org/packages/g1fef%2Flaravel-password-policy) | v1.0.0 |  | Configurable Laravel password rules, offline Blade strength meter and LANHIBP-f… |
| 2026-12-26 12:46:38 | [adachsoft/file-browser-bundle](https://www.nuget.org/packages/adachsoft%2Ffile-browser-bundle) | v0.1.0 | Arkadiusz Adach | Symfony bundle exposing the read-only adachsoft/file-browser over HTTP. |
| 2026-12-26 12:53:16 | [sagar1081/librenms-smart-map](https://www.nuget.org/packages/sagar1081%2Flibrenms-smart-map) | v1.0.0 | Sagar Penti | Smart Map for LibreNMS: network topology map with live link status, traffic, ca… |
| 2026-12-26 12:53:53 | [tryhackx/flarum-magnet-link](https://www.nuget.org/packages/tryhackx%2Fflarum-magnet-link) | 2.12.0 | TryHackX | Magnet links for Flarum: a card with the name, size, seeders and clicks, and th… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
