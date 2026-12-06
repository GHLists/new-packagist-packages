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

## Latest list — 2026-12-06 19:21 UTC

New packages created between 2026-12-06 18:19 UTC and 2026-12-06 19:21 UTC.

[Full CSV](data/new-packagist-packages-2026-12-06T19-21-35-597257Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-06 18:31:24 | [winternet-studio/jensenfw2](https://www.nuget.org/packages/winternet-studio%2Fjensenfw2) | v1.0.0 | Allan Jensen | Framework of easy-to-use, commonly needed functions |
| 2026-12-06 18:49:10 | [cicocash/cicopay](https://www.nuget.org/packages/cicocash%2Fcicopay) | v1.0.1 |  | CICO Pay for PHP servers: ask a customer to pay, read the status, verify webhoo… |
| 2026-12-06 18:54:59 | [sextanet/transbank-sandbox](https://www.nuget.org/packages/sextanet%2Ftransbank-sandbox) | 0.1.0 | SextaNet | Local Transbank sandbox (Webpay Plus and Oneclick) for Laravel tests |
| 2026-12-06 19:02:45 | [mblunck/cozy-backend](https://www.nuget.org/packages/mblunck%2Fcozy-backend) | 14.0.1 |  | Accompanying extension for the TYPO3 housekeeping presentation |
| 2026-12-06 19:10:01 | [shoplygg/shoply-php](https://www.nuget.org/packages/shoplygg%2Fshoply-php) | v0.12.9 |  | Shoply's API from your own server: every route as a method, safe retries, pages… |
| 2026-12-06 19:15:47 | [dev4press/wporg-php-sdk](https://www.nuget.org/packages/dev4press%2Fwporg-php-sdk) | 1.0.0 |  | WordPress.org PHP SDK |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
