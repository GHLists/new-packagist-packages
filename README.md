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

## Latest list — 2026-12-11 13:22 UTC

New packages created between 2026-12-11 12:19 UTC and 2026-12-11 13:22 UTC.

[Full CSV](data/new-packagist-packages-2026-12-11T13-22-18-280729Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-11 12:23:21 | [tombroucke/otomaties-carman-client](https://www.nuget.org/packages/tombroucke%2Fotomaties-carman-client) | 1.1.0 | Tom Broucke | A client for Carman API. |
| 2026-12-11 12:26:27 | [shoplygg/shoply-php](https://www.nuget.org/packages/shoplygg%2Fshoply-php) | v0.13.4 |  | Shoply's API from your own server: every route as a method, safe retries, pages… |
| 2026-12-11 12:35:33 | [nonini/protocol-jsonrpc](https://www.nuget.org/packages/nonini%2Fprotocol-jsonrpc) | v0.13.0 | Thomas Gelf | JsonRPC Connection implementation |
| 2026-12-11 13:03:08 | [koderia-creative-lab/laravel-airgate](https://www.nuget.org/packages/koderia-creative-lab%2Flaravel-airgate) | v1.0.0 | Koderia Creative Lab | A Laravel client for the Airgate payment API. |
| 2026-12-11 13:12:08 | [nonini/systemd](https://www.nuget.org/packages/nonini%2Fsystemd) | v0.5.0 | Thomas Gelf | systemd-related library |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
