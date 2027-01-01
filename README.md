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

## Latest list — 2027-01-01 13:22 UTC

New packages created between 2027-01-01 12:19 UTC and 2027-01-01 13:22 UTC.

[Full CSV](data/new-packagist-packages-2027-01-01T13-22-11-733478Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2027-01-01 12:38:44 | [audienceacuity/aa-api](https://www.nuget.org/packages/audienceacuity%2Faa-api) | 1.0.0 |  | Client for the Audience Acuity API. |
| 2027-01-01 12:44:00 | [protikhore/laravel-input-guard](https://www.nuget.org/packages/protikhore%2Flaravel-input-guard) | v1.0.0 | Protik Hore | Stop Laravel from saving partial data when a form exceeds PHP's max_input_vars. |
| 2027-01-01 12:47:54 | [wyrihaximus/structarmed-config](https://www.nuget.org/packages/wyrihaximus%2Fstructarmed-config) | 0.1.0 | Cees-Jan Kiewiet | 🏛️ StructArmed configuration tooling |
| 2027-01-01 12:49:04 | [datlechin/flarum-bulk-actions](https://www.nuget.org/packages/datlechin%2Fflarum-bulk-actions) | v1.0.0 | Ngo Quoc Dat | Select several discussions or posts and hide, lock, tag, approve or delete them… |
| 2027-01-01 13:05:32 | [infrangible/m2-catalog-product-badge-hyva](https://www.nuget.org/packages/infrangible%2Fm2-catalog-product-badge-hyva) | 1.0.0 | Andreas Knollmann | Shows the badges New, Sale and Sold Out of Product Badges on the product images… |
| 2027-01-01 13:15:12 | [datlechin/flarum-katex](https://www.nuget.org/packages/datlechin%2Fflarum-katex) | v1.0.0 | Ngo Quoc Dat | Write math in posts with TeX, rendered by KaTeX and served from your own forum. |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
