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

## Latest list — 2026-12-09 09:21 UTC

New packages created between 2026-12-09 08:20 UTC and 2026-12-09 09:21 UTC.

[Full CSV](data/new-packagist-packages-2026-12-09T09-21-55-978769Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-09 08:24:48 | [team-nifty-gmbh/nuxbe-oauth](https://www.nuget.org/packages/team-nifty-gmbh%2Fnuxbe-oauth) | v0.1.0 | Team Nifty GmbH | OAuth 2.1 authorization server with PKCE for native and MCP clients of Flux ERP… |
| 2026-12-09 08:43:30 | [webcito/bs-photo-gallery](https://www.nuget.org/packages/webcito%2Fbs-photo-gallery) | v1.0.0 | Thomas Kirsch | A jQuery photo gallery with responsive previews, configurable transitions, and… |
| 2026-12-09 08:47:55 | [informaticauco/simplesamlphp-module-ucoreleasetest](https://www.nuget.org/packages/informaticauco%2Fsimplesamlphp-module-ucoreleasetest) | v0.1.1 | Sergio Gómez | SimpleSAMLphp 2.x module that builds and runs an IdP's authproc chain for an SP… |
| 2026-12-09 08:58:14 | [adachsoft/web-traffic](https://www.nuget.org/packages/adachsoft%2Fweb-traffic) | v0.1.0 | Arkadiusz Adach | Framework-independent web traffic recording, aggregation, and retention service… |
| 2026-12-09 09:02:43 | [ignitershop/skeleton](https://www.nuget.org/packages/ignitershop%2Fskeleton) | v0.1.0 |  | A new shop on IgniterShop, the e-commerce platform for CodeIgniter 4: composer… |
| 2026-12-09 09:14:43 | [ignitershop/ignitershop](https://www.nuget.org/packages/ignitershop%2Fignitershop) | v0.1.0 |  | IgniterShop: an e-commerce platform for CodeIgniter 4 (catalog, cart, checkout,… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
