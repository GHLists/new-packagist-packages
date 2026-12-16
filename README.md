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

## Latest list — 2026-12-16 23:22 UTC

New packages created between 2026-12-16 22:22 UTC and 2026-12-16 23:22 UTC.

[Full CSV](data/new-packagist-packages-2026-12-16T23-22-04-718057Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-16 22:22:53 | [kadvora/module-locksonar](https://www.nuget.org/packages/kadvora%2Fmodule-locksonar) | v1.0.1 | Kadvora | Passive read-only security vulnerability, isolated patch, third-party advisory,… |
| 2026-12-16 22:23:34 | [pierreminiggio/http-transport](https://www.nuget.org/packages/pierreminiggio%2Fhttp-transport) | 1.0.0 |  | A tiny HTTPS transport (interface, curl implementation, test double) shared by… |
| 2026-12-16 22:28:27 | [pierreminiggio/youtube-client](https://www.nuget.org/packages/pierreminiggio%2Fyoutube-client) | 1.0.0 |  | A small YouTube Data API v3 client: resumable uploads, thumbnails, playlists, s… |
| 2026-12-16 22:33:32 | [pierreminiggio/text-translator](https://www.nuget.org/packages/pierreminiggio%2Ftext-translator) | 1.0.0 |  | Google Cloud Translation (Basic) with a remembered cache and a monthly characte… |
| 2026-12-16 22:36:44 | [mglaman/garmin-connect-personal-api](https://www.nuget.org/packages/mglaman%2Fgarmin-connect-personal-api) | 0.1.0 | Matt Glaman | A PHP client for the Garmin Connect Personal API, with typed models from Garmin… |
| 2026-12-16 23:00:12 | [rollgate/rollgate](https://www.nuget.org/packages/rollgate%2Frollgate) | v0.1.1 | Farid HaghGooyan | Self-hosted feature flags for PHP, stored in the Redis you already run. Sticky… |
| 2026-12-16 23:01:16 | [nuklon/payment-gateway](https://www.nuget.org/packages/nuklon%2Fpayment-gateway) | v1.0.0 | Nuklon | Unified php payment gateway for fiat, crypto and telegram stars |
| 2026-12-16 23:10:43 | [lionsmantle/postmark](https://www.nuget.org/packages/lionsmantle%2Fpostmark) | v0.1.0 |  | Saloon-based PHP client for the Postmark email API |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
