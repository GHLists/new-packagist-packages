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

## Latest list — 2027-01-02 10:19 UTC

New packages created between 2027-01-02 09:20 UTC and 2027-01-02 10:19 UTC.

[Full CSV](data/new-packagist-packages-2027-01-02T10-19-24-185944Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2027-01-02 09:30:09 | [brunoscode/laravel-seo-geo](https://www.nuget.org/packages/brunoscode%2Flaravel-seo-geo) | v0.1.0 | Bruno Magnani | SEO and GEO for Laravel: SEO fields, head tags, sitemap, redirects, structured… |
| 2027-01-02 09:43:57 | [ohmyfin/ohmyfin-php](https://www.nuget.org/packages/ohmyfin%2Fohmyfin-php) | 1.1.0 | Ohmyfin | Sanctions screening and payment checks from PHP: the official Ohmyfin SDK. Scre… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
