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

## Latest list — 2027-01-02 05:21 UTC

New packages created between 2027-01-02 04:21 UTC and 2027-01-02 05:21 UTC.

[Full CSV](data/new-packagist-packages-2027-01-02T05-21-26-89518Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2027-01-02 04:27:59 | [launchyay/before_launch](https://www.nuget.org/packages/launchyay%2Fbefore_launch) | 1.0.0 | LaunchYay | Names what is easy to forget before your Elgg site opens: mail that goes nowher… |
| 2027-01-02 04:41:13 | [blockberg/drupal](https://www.nuget.org/packages/blockberg%2Fdrupal) | v0.1.0 | Yang | Blockberg for Drupal: write content with the WordPress block editor. |
| 2027-01-02 04:45:28 | [sumlator/sumlator](https://www.nuget.org/packages/sumlator%2Fsumlator) | v1.0.0 | Sumlator | Zero-dependency PHP 8.1+ SDK (PSR-4) for Sumlator — Multi-Source Website Rankin… |
| 2027-01-02 04:48:01 | [automatio/ti-ext-menuimport](https://www.nuget.org/packages/automatio%2Fti-ext-menuimport) | v1.0.0 | Automatio | Import your menu from your current website into TastyIgniter. Give the address… |
| 2027-01-02 04:50:41 | [maatify/php-currency](https://www.nuget.org/packages/maatify%2Fphp-currency) | v1.0.0-rc.1 | Maatify | ISO 4217 currency management with direct PDO repositories |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
