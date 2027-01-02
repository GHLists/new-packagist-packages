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

## Latest list — 2027-01-02 06:20 UTC

New packages created between 2027-01-02 05:21 UTC and 2027-01-02 06:20 UTC.

[Full CSV](data/new-packagist-packages-2027-01-02T06-20-18-143284Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2027-01-02 05:23:32 | [vedika-io/vedika-sdk](https://www.nuget.org/packages/vedika-io%2Fvedika-sdk) | v0.1.0 |  | The PHP client for the Vedika astrology API. |
| 2027-01-02 05:33:41 | [cloakwp/media-references](https://www.nuget.org/packages/cloakwp%2Fmedia-references) | v0.1.0 |  | Find image attachments in WordPress posts, blocks and ACF fields. |
| 2027-01-02 05:41:59 | [cloakwp/yoast](https://www.nuget.org/packages/cloakwp%2Fyoast) | v0.1.0 |  | Rewrite Yoast schema URLs and add FAQ and service data to WordPress page graphs. |
| 2027-01-02 05:49:14 | [arca-facturacion/arca-facturacion](https://www.nuget.org/packages/arca-facturacion%2Farca-facturacion) | v0.4.1 | Javier Ghio | Integracion guiada y segura de facturacion electronica ARCA para PHP. |
| 2027-01-02 06:01:51 | [itrukhin/bxkint](https://www.nuget.org/packages/itrukhin%2Fbxkint) | v1.0.0 | Ivan Trukhin | Permanent Kint debug info for admin user in 1C-Bitrix |
| 2027-01-02 06:13:47 | [as-labs/as-freelancer-theme](https://www.nuget.org/packages/as-labs%2Fas-freelancer-theme) | 1.0.0 | Ayush Singh | AS Freelancer Theme - Modern animated freelancer portfolio theme for TYPO3 v14:… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
