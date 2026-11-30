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

## Latest list — 2026-11-30 00:19 UTC

New packages created between 2026-11-29 23:21 UTC and 2026-11-30 00:19 UTC.

[Full CSV](data/new-packagist-packages-2026-11-30T00-19-10-885748Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-11-29 23:40:51 | [angelvilaplana/module-visual-search-hyva](https://www.nuget.org/packages/angelvilaplana%2Fmodule-visual-search-hyva) | 1.0.0 |  | Hyvä Themes compatibility for the Magento 2 visual search module: search the ca… |
| 2026-11-29 23:58:16 | [mily/magento2-ooh-widget](https://www.nuget.org/packages/mily%2Fmagento2-ooh-widget) | v0.1.1 |  | Mily OOH Checkout Widget for Magento 2: parcel locker and parcel shop selection… |
| 2026-11-30 00:11:34 | [spline/framework](https://www.nuget.org/packages/spline%2Fframework) | v0.1.0 | Maarten Thiebou | A lean PHP framework built on Symfony components and Doctrine ORM, with hand-wi… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
