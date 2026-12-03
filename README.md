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

## Latest list — 2026-12-03 16:23 UTC

New packages created between 2026-12-03 15:19 UTC and 2026-12-03 16:23 UTC.

[Full CSV](data/new-packagist-packages-2026-12-03T16-23-11-819913Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-03 15:22:13 | [infrangible/m2-ai-product-feed](https://www.nuget.org/packages/infrangible%2Fm2-ai-product-feed) | 1.0.0 | Andreas Knollmann | Brings the products of the shop into ChatGPT: a product feed in the format of O… |
| 2026-12-03 15:23:21 | [denetorus/galaxy-application-rest-api](https://www.nuget.org/packages/denetorus%2Fgalaxy-application-rest-api) | v0.1.0 |  | Runs PHP controller actions for HTTP requests and presents their results as JSO… |
| 2026-12-03 15:33:41 | [selapay/sela-php](https://www.nuget.org/packages/selapay%2Fsela-php) | v1.1.0 |  | Sela Pay PHP library — payments and webhook verification |
| 2026-12-03 15:38:00 | [jeffersongoncalves/filament-review-rateable](https://www.nuget.org/packages/jeffersongoncalves%2Ffilament-review-rateable) | 3.0.0 | Jefferson Gonçalves | Filament components (star rating field, column, entry and reviews relation mana… |
| 2026-12-03 15:47:03 | [graystackit/laravel-pingen-api](https://www.nuget.org/packages/graystackit%2Flaravel-pingen-api) | v0.1.0 | GraystackIT | Laravel package for the Pingen print-and-post API and its webhooks, powered by… |
| 2026-12-03 16:08:44 | [mihai-stana/spryker-paypal](https://www.nuget.org/packages/mihai-stana%2Fspryker-paypal) | v1.0.2 | Mihai Stana | Direct PayPal (Orders v2) payment integration for Spryker Commerce OS: Yves, Gl… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
