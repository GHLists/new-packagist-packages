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

## Latest list — 2026-12-30 06:20 UTC

New packages created between 2026-12-30 05:19 UTC and 2026-12-30 06:20 UTC.

[Full CSV](data/new-packagist-packages-2026-12-30T06-20-26-998664Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-30 05:37:04 | [cryptonly/sdk](https://www.nuget.org/packages/cryptonly%2Fsdk) | v1.7.2 |  | Official PHP SDK for the Cryptonly merchant API: invoices, deposits, withdrawal… |
| 2026-12-30 05:52:03 | [infrangible/m2-customer-age-check](https://www.nuget.org/packages/infrangible%2Fm2-customer-age-check) | 1.0.0 | Andreas Knollmann | Checks the age of customers by their date of birth, at the registration and in… |
| 2026-12-30 06:01:56 | [h4kuna/cnb-api](https://www.nuget.org/packages/h4kuna%2Fcnb-api) | v1.0.0 | Milan Matějček | Client for the JSON API of the Czech National Bank (ČNB): exchange rates, PRIBO… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
