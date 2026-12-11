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

## Latest list — 2026-12-11 04:19 UTC

New packages created between 2026-12-11 03:20 UTC and 2026-12-11 04:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-11T04-19-29-826004Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-11 03:31:48 | [nfse-nacional/danfse-php](https://www.nuget.org/packages/nfse-nacional%2Fdanfse-php) | v0.1.0 | a21ns1g4ts | This is my package danfse-php |
| 2026-12-11 03:47:50 | [adammpkins/html-typst](https://www.nuget.org/packages/adammpkins%2Fhtml-typst) | v0.1.0 | Adam Perkins | A converter that turns HTML fragments into Typst markup |
| 2026-12-11 03:55:59 | [enhavo/cms-skeleton](https://www.nuget.org/packages/enhavo%2Fcms-skeleton) | 0.15.0 |  | Project skeleton for the enhavo CMS |
| 2026-12-11 04:19:11 | [adachsoft/payment-contracts](https://www.nuget.org/packages/adachsoft%2Fpayment-contracts) | v0.1.0 | Arkadiusz Adach | Provider-independent payment gateway contract: hosted checkout and normalized w… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
