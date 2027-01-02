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

## Latest list — 2027-01-02 19:23 UTC

New packages created between 2027-01-02 18:19 UTC and 2027-01-02 19:23 UTC.

[Full CSV](data/new-packagist-packages-2027-01-02T19-23-55-35734Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2027-01-02 18:29:10 | [j87nl/laravel-tado](https://www.nuget.org/packages/j87nl%2Flaravel-tado) | v0.1.0 | Johan Montenij | Reads tado X rooms and sets timed temperatures from a Laravel app. |
| 2027-01-02 18:33:32 | [skip-the-rest/flarum-software-cost](https://www.nuget.org/packages/skip-the-rest%2Fflarum-software-cost) | v1.0.1 | Skip The Rest | [cost tool=calendly people=7] in a post becomes what that tool costs for your n… |
| 2027-01-02 18:34:00 | [expression-digital/craft-rummage](https://www.nuget.org/packages/expression-digital%2Fcraft-rummage) | 1.0.1 |  | Website search with AI answers, typo correction and filters. Works with Craft C… |
| 2027-01-02 18:35:37 | [par/collections](https://www.nuget.org/packages/par%2Fcollections) | v0.2.0 |  | Mutable and immutable collections for PHP that compare their elements by value. |
| 2027-01-02 18:35:37 | [par/stream](https://www.nuget.org/packages/par%2Fstream) | v0.1.0 |  | Lazy steps over arrays, collections and generators for PHP, in the style of Jav… |
| 2027-01-02 18:37:29 | [yii2-extensions/ui-awesome](https://www.nuget.org/packages/yii2-extensions%2Fui-awesome) | 0.1.0 | Wilmer Arambula | UI Awesome forms for Yii2 models: fields, server and client validation on Yii 2… |
| 2027-01-02 18:47:02 | [uams-web/patches-loupe-php-loupe](https://www.nuget.org/packages/uams-web%2Fpatches-loupe-php-loupe) | v1.0.0 |  | Patches UAMS-Web repositories apply to loupe/loupe |
| 2027-01-02 18:47:11 | [kiltau/anchor](https://www.nuget.org/packages/kiltau%2Fanchor) | v1.0.0 | Dmitrij Kiltau | Anchors for content elements: editors name an element, links lead to it |
| 2027-01-02 18:50:26 | [cloakwp/acf-migrations](https://www.nuget.org/packages/cloakwp%2Facf-migrations) | v0.1.0 |  | Plan, run and roll back ACF field migrations in WordPress. |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
