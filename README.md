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

## Latest list — 2027-01-01 16:21 UTC

New packages created between 2027-01-01 15:21 UTC and 2027-01-01 16:21 UTC.

[Full CSV](data/new-packagist-packages-2027-01-01T16-21-55-010118Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2027-01-01 15:24:07 | [veiled-official/veiled-php](https://www.nuget.org/packages/veiled-official%2Fveiled-php) | v0.1.0 | Veiled Team | Official PHP 8.2+ Bot API v10 & Gateway v10 SDK for Veiled with zero external r… |
| 2027-01-01 15:25:04 | [infrangible/m2-catalog-product-price-calculation-hyva](https://www.nuget.org/packages/infrangible%2Fm2-catalog-product-price-calculation-hyva) | 1.0.0 | Andreas Knollmann | Shows personal prices, for example prices of single customers, on product pages… |
| 2027-01-01 15:36:29 | [andreybolonin/pbre](https://www.nuget.org/packages/andreybolonin%2Fpbre) | v0.3.0 |  | Evaluate, explain and simulate declarative business rules in PHP. |
| 2027-01-01 15:50:17 | [totyadev/filament-admin-tools](https://www.nuget.org/packages/totyadev%2Ffilament-admin-tools) | v1.0.0 | totyadev | Filament 4 & 5 plugin: mail log, background jobs, mail settings (SMTP / Microso… |
| 2027-01-01 15:52:31 | [wemanage/magento-connector](https://www.nuget.org/packages/wemanage%2Fmagento-connector) | v1.0.1 |  | WEmanage Connector for Magento 2.4.x, Adobe Commerce, and Mage-OS — real-time o… |
| 2027-01-01 16:02:33 | [adachsoft/public-api-scanner-tool](https://www.nuget.org/packages/adachsoft%2Fpublic-api-scanner-tool) | v0.1.0 | Arkadiusz Adach | An AI tool that shows an agent the public API of a Composer package, based on p… |
| 2027-01-01 16:04:53 | [unwahas/tool-commands](https://www.nuget.org/packages/unwahas%2Ftool-commands) | v1.0.4 | Brian.69 | A modern PHP library with Laravel Artisan code quality and architecture scanner… |
| 2027-01-01 16:07:49 | [limenet/laravel-adminer](https://www.nuget.org/packages/limenet%2Flaravel-adminer) | 1.0.0 | Linus Metzler; Winnie Lin | Adminer database management for Laravel, closed by default and kept up to date |
| 2027-01-01 16:14:45 | [ui-awesome/html-component-bootstrap5](https://www.nuget.org/packages/ui-awesome%2Fhtml-component-bootstrap5) | 0.1.0 | Wilmer Arambula | Bootstrap 5 and Bootstrap 6 themes for components, form fields and widgets: the… |
| 2027-01-01 16:14:45 | [ui-awesome/theme-bootstrap](https://www.nuget.org/packages/ui-awesome%2Ftheme-bootstrap) | 0.1.0 | Wilmer Arambula | Bootstrap 5 and Bootstrap 6 themes for components, form fields and widgets: the… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
