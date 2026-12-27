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

## Latest list — 2026-12-27 08:19 UTC

New packages created between 2026-12-27 07:22 UTC and 2026-12-27 08:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-27T08-19-18-398536Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-27 07:27:55 | [atelier/avatar](https://www.nuget.org/packages/atelier%2Favatar) | v0.7.0 | Simon André | Generate deterministic SVG avatars in PHP from names, email addresses or accoun… |
| 2026-12-27 07:29:40 | [hitechcloud/paymenter-core](https://www.nuget.org/packages/hitechcloud%2Fpaymenter-core) | v0.1.1 |  | Shared Paymenter integration for HiTechCloud reseller extensions: server-extens… |
| 2026-12-27 07:43:13 | [kiajahan/product-price-reader](https://www.nuget.org/packages/kiajahan%2Fproduct-price-reader) | v0.1.0 | Kiamars Jahangiry | Read the price, currency and stock status from the HTML of a product page. No d… |
| 2026-12-27 07:43:31 | [hitechcloud/blesta-core](https://www.nuget.org/packages/hitechcloud%2Fblesta-core) | v0.1.1 |  | Shared Blesta integration for HiTechCloud reseller modules: service module and… |
| 2026-12-27 07:50:40 | [hitechcloud/clientexec-core](https://www.nuget.org/packages/hitechcloud%2Fclientexec-core) | v0.1.1 |  | Shared ClientExec integration for HiTechCloud reseller plugins: server and regi… |
| 2026-12-27 07:51:17 | [hitechcloud/sdk](https://www.nuget.org/packages/hitechcloud%2Fsdk) | v2.1.0 | HiTechCloud | Official PHP SDK for the HiTechCloud User API |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
