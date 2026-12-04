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

## Latest list — 2026-12-04 06:20 UTC

New packages created between 2026-12-04 05:20 UTC and 2026-12-04 06:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-04T06-20-13-890665Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-04 05:41:21 | [klsoft/yii3-cms-site-bootstrap5](https://www.nuget.org/packages/klsoft%2Fyii3-cms-site-bootstrap5) | 1.0.0 |  | The package provides a website built using the Bootstrap 5 framework and manage… |
| 2026-12-04 05:46:24 | [eugene-erg/messageformat2-parser](https://www.nuget.org/packages/eugene-erg%2Fmessageformat2-parser) | 1.0.0 |  | Unicode MessageFormat 2 (MF2) for PHP: parses messages into the interchange dat… |
| 2026-12-04 05:49:01 | [starpago/sdk](https://www.nuget.org/packages/starpago%2Fsdk) | v0.4.0 | Starpago | Merchant open API SDK (Ed25519 / RFC 9421 signing, X25519 sealed box body encry… |
| 2026-12-04 05:56:25 | [klsoft/yii3-cms](https://www.nuget.org/packages/klsoft%2Fyii3-cms) | 1.0.0 |  | A content management system based on the Yii3 framework that uses the Doctrine… |
| 2026-12-04 06:08:40 | [steven-qiang/yande-client](https://www.nuget.org/packages/steven-qiang%2Fyande-client) | v1.0.0 |  | Get post, tag and tag-search data from yande.re via its public JSON API |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
