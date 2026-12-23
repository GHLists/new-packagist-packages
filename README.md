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

## Latest list — 2026-12-23 04:22 UTC

New packages created between 2026-12-23 03:21 UTC and 2026-12-23 04:22 UTC.

[Full CSV](data/new-packagist-packages-2026-12-23T04-22-38-986025Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-23 03:56:50 | [musevideoai/shot-timeline](https://www.nuget.org/packages/musevideoai%2Fshot-timeline) | v0.1.0 |  | Plan frame-accurate clip ranges with cuts and pairwise crossfades. |
| 2026-12-23 04:05:57 | [vikdon/brandx](https://www.nuget.org/packages/vikdon%2Fbrandx) | v1.0.0 | Viktor Donner | Read, validate, edit and write BRANDX 1.0 brand kits in PHP. |
| 2026-12-23 04:20:40 | [qudslab/commonssl](https://www.nuget.org/packages/qudslab%2Fcommonssl) | v0.0.3 | QudsLab | CommonSSL (Common Standard Security Library): standard post-quantum TLS 1.3 and… |
| 2026-12-23 04:20:41 | [qudslab/tinyssl](https://www.nuget.org/packages/qudslab%2Ftinyssl) | v0.0.3 | QudsLab | TinySSL (Tiny Super Secure Layer): small post-quantum TLS 1.3 and crypto librar… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
