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

## Latest list — 2026-12-14 01:20 UTC

New packages created between 2026-12-14 00:20 UTC and 2026-12-14 01:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-14T01-20-48-886529Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-14 00:30:49 | [skyraptor/laravel-sitemap-filament-media-library](https://www.nuget.org/packages/skyraptor%2Flaravel-sitemap-filament-media-library) | v0.1.0-beta.3 | Patrick Henninger | Filament Media Library Pro integration for skyraptor/laravel-sitemap. |
| 2026-12-14 00:44:45 | [gemvc/mesh-aggregator](https://www.nuget.org/packages/gemvc%2Fmesh-aggregator) | 0.1.0 | Ali Khorsandfard | Optional Mesh Aggregator: explicit external ingress onto existing Mesh HTTP and… |
| 2026-12-14 01:10:05 | [se7enxweb/exp_sso](https://www.nuget.org/packages/se7enxweb%2Fexp_sso) | v1.0.0 | 7x | Exponential Single Sign-On: sign in once on a login site and be signed in on ev… |
| 2026-12-14 01:16:59 | [justiceroyale1/laravel-webhook-shield](https://www.nuget.org/packages/justiceroyale1%2Flaravel-webhook-shield) | v0.1.0 |  | Self-hosted webhook ingestion, buffering, retries and delivery monitoring for L… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
