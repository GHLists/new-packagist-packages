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

## Latest list — 2026-12-12 04:21 UTC

New packages created between 2026-12-12 03:22 UTC and 2026-12-12 04:21 UTC.

[Full CSV](data/new-packagist-packages-2026-12-12T04-21-08-535772Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-12 03:56:33 | [nevessoftware/ns-orb](https://www.nuget.org/packages/nevessoftware%2Fns-orb) | v1.0.0 | Philip Neves | CORBA-inspired Object Request Broker (ORB) over Laravel Reverb WebSockets with… |
| 2026-12-12 04:00:45 | [ekssl/sdk](https://www.nuget.org/packages/ekssl%2Fsdk) | v0.1.0 |  | PHP client for the EKSSL certificate OpenAPI |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
