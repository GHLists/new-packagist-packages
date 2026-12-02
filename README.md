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

## Latest list — 2026-12-02 02:19 UTC

New packages created between 2026-12-02 01:20 UTC and 2026-12-02 02:19 UTC.

[Full CSV](data/new-packagist-packages-2026-12-02T02-19-48-189636Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-02 01:46:47 | [hudhaifas-forks/silverstripe-watermarking](https://www.nuget.org/packages/hudhaifas-forks%2Fsilverstripe-watermarking) | 6.0.0 | Sam Jarvis | Watermarking for images in SilverStripe |
| 2026-12-02 01:59:49 | [bossartemii/matframe](https://www.nuget.org/packages/bossartemii%2Fmatframe) | v0.1.2 |  | PHP helpers for MatFrame, an <iframe> wrapper web component: auto-height, Promi… |
| 2026-12-02 02:17:04 | [iconify-set/mdi](https://www.nuget.org/packages/iconify-set%2Fmdi) | 2.2.565 |  | Material Design Icons from Iconify: a PHP enum of every icon name, plus the set… |
| 2026-12-02 02:17:42 | [uams-web/patches-pestphp-pest](https://www.nuget.org/packages/uams-web%2Fpatches-pestphp-pest) | v1.0.0 |  | Patches UAMS-Web repositories apply to pestphp/pest |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
