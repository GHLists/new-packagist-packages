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

## Latest list — 2026-12-19 10:19 UTC

New packages created between 2026-12-19 09:23 UTC and 2026-12-19 10:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-19T10-19-06-457935Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-19 09:37:58 | [sitekit/discuss](https://www.nuget.org/packages/sitekit%2Fdiscuss) | 0.1.4 | Sitekit Team | 一个轻量讨论扩展，支持频道、主题、回复与无刷新通知。 |
| 2026-12-19 09:59:49 | [noor-infotech/php-whatsapp-order-link](https://www.nuget.org/packages/noor-infotech%2Fphp-whatsapp-order-link) | v0.1.0 | Noor Infotech & Software Solu… | A small, framework-free PHP library for building WhatsApp order links (wa.me) —… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
