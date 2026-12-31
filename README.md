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

## Latest list — 2026-12-31 21:21 UTC

New packages created between 2026-12-31 20:20 UTC and 2026-12-31 21:21 UTC.

[Full CSV](data/new-packagist-packages-2026-12-31T21-21-19-443301Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-31 20:32:14 | [psalm/plugin-drupal](https://www.nuget.org/packages/psalm%2Fplugin-drupal) | 0.1.0 |  | A Psalm plugin for Drupal: types, taint analysis and unused code |
| 2026-12-31 20:32:22 | [infrangible/m2-customer-group-price-preview](https://www.nuget.org/packages/infrangible%2Fm2-customer-group-price-preview) | 1.1.0 | Andreas Knollmann | Shows on the product page which price a customer would get in another customer… |
| 2026-12-31 20:34:13 | [kiltau/not-found-monitor](https://www.nuget.org/packages/kiltau%2Fnot-found-monitor) | v1.0.0 | Dmitrij Kiltau | Backend module that lists requested addresses that don't exist and creates redi… |
| 2026-12-31 20:59:28 | [jiglink/jiglink](https://www.nuget.org/packages/jiglink%2Fjiglink) | 0.4.0 | Eventee s.r.o. | The Jiglink API from PHP: deep links that survive the install. One class, no de… |
| 2026-12-31 21:15:31 | [infrangible/m2-catalog-product-list-block](https://www.nuget.org/packages/infrangible%2Fm2-catalog-product-list-block) | 1.0.0 | Andreas Knollmann | Base for modules that show a list of products on a page, such as recommendation… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
