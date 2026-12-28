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

## Latest list — 2026-12-28 09:22 UTC

New packages created between 2026-12-28 08:19 UTC and 2026-12-28 09:22 UTC.

[Full CSV](data/new-packagist-packages-2026-12-28T09-22-10-945251Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-28 08:32:57 | [pbd-kn/contao-besslichschmuck-ki](https://www.nuget.org/packages/pbd-kn%2Fcontao-besslichschmuck-ki) | 1.0.0 |  | KI-gestützte Schmuckartikelsuche für Contao |
| 2026-12-28 08:41:06 | [xslain/xslainblaze](https://www.nuget.org/packages/xslain%2Fxslainblaze) | v1.0.0 | Xslain Innovations Limited | Blazing-fast database interface, multi-layer cache, batch loader, single-pass a… |
| 2026-12-28 08:51:00 | [brf-tech/cognate-laravel](https://www.nuget.org/packages/brf-tech%2Fcognate-laravel) | v0.1.0-beta.1 | BRF Tech | Cognate for Laravel: the PHP side of the bridge and converter from Laravel PHP… |
| 2026-12-28 08:52:19 | [magentofullstackdev/module-hyperion-compat-stripe](https://www.nuget.org/packages/magentofullstackdev%2Fmodule-hyperion-compat-stripe) | v0.1.0 | Sergiu Ro | Makes Stripe's official Magento module (stripe/stripe-payments) work in the Hyp… |
| 2026-12-28 09:00:29 | [magentofullstackdev/module-hyperion-compat-mollie](https://www.nuget.org/packages/magentofullstackdev%2Fmodule-hyperion-compat-mollie) | v0.1.0 | Sergiu Ro | Makes Mollie's official Magento module (mollie/magento2) work in the Hyperion c… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
