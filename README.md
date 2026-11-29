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

## Latest list — 2026-11-29 20:22 UTC

New packages created between 2026-11-29 19:21 UTC and 2026-11-29 20:22 UTC.

[Full CSV](data/new-packagist-packages-2026-11-29T20-22-10-853274Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-11-29 19:21:29 | [solidping/solidping](https://www.nuget.org/packages/solidping%2Fsolidping) | v0.1.0 |  | Official PHP SDK for SolidPing: manage checks, incidents and status pages from… |
| 2026-11-29 19:27:48 | [uams-web/aether-clinical](https://www.nuget.org/packages/uams-web%2Faether-clinical) | v0.1.0 | UAMS Web Services; Josh Daugh… | The clinical collections, the clinical provider layer and the Find a Doc blocks… |
| 2026-11-29 20:05:27 | [paulrbrt/nord-single-egress](https://www.nuget.org/packages/paulrbrt%2Fnord-single-egress) | v0.1.0 |  | One egress process for a single-device VPN account: shared login gate, warm tun… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
