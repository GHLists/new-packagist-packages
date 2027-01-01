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

## Latest list — 2027-01-01 01:21 UTC

New packages created between 2027-01-01 00:19 UTC and 2027-01-01 01:21 UTC.

[Full CSV](data/new-packagist-packages-2027-01-01T01-21-10-485112Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2027-01-01 00:24:09 | [opensolutions/parley](https://www.nuget.org/packages/opensolutions%2Fparley) | 0.2.0 |  | Vendor and protocol independent access to switches, routers and other network d… |
| 2027-01-01 00:36:11 | [turmite/magento2-payment](https://www.nuget.org/packages/turmite%2Fmagento2-payment) | 1.0.0 | Turmite | Crypto payments for Magento Open Source, Adobe Commerce and Mage-OS through you… |
| 2027-01-01 00:36:19 | [turmite/shopware-payment](https://www.nuget.org/packages/turmite%2Fshopware-payment) | 1.0.0 | Turmite | Crypto payments for Shopware 6 through your own Turmite server: Bitcoin, Monero… |
| 2027-01-01 00:36:28 | [turmite/bagisto-payment](https://www.nuget.org/packages/turmite%2Fbagisto-payment) | v1.0.0 | Turmite | Crypto payment method for Bagisto: take Bitcoin, Monero, USDT, USDC and more in… |
| 2027-01-01 00:59:44 | [adachsoft/project-metrics-duplication](https://www.nuget.org/packages/adachsoft%2Fproject-metrics-duplication) | v0.1.0 | Arkadiusz Adach | PHP code duplication metrics provider for adachsoft/project-metrics using a loc… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
