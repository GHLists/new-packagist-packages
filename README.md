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

## Latest list — 2026-12-22 20:23 UTC

New packages created between 2026-12-22 19:20 UTC and 2026-12-22 20:23 UTC.

[Full CSV](data/new-packagist-packages-2026-12-22T20-23-46-782777Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-22 19:27:34 | [stijnhau/notification-bundle](https://www.nuget.org/packages/stijnhau%2Fnotification-bundle) | v0.1.0 |  | In-app notifications for Symfony apps: a list per user, browser push and email,… |
| 2026-12-22 19:29:34 | [qwiktest/qwiktest-php](https://www.nuget.org/packages/qwiktest%2Fqwiktest-php) | v0.1.1 | Qwiktest | Official PHP library for the Qwiktest API: tests, enrolments, SSO launch links,… |
| 2026-12-22 19:32:48 | [dmlab/module-profit-google-ads](https://www.nuget.org/packages/dmlab%2Fmodule-profit-google-ads) | 0.0.1 |  | Google Ads channel of the DMLab profit suite for Magento 2: sends the profit of… |
| 2026-12-22 19:32:53 | [dmlab/module-profit-meta](https://www.nuget.org/packages/dmlab%2Fmodule-profit-meta) | 0.0.1 |  | Meta channel of the DMLab profit suite for Magento 2: sends the profit of an or… |
| 2026-12-22 19:32:58 | [dmlab/module-profit-ga4](https://www.nuget.org/packages/dmlab%2Fmodule-profit-ga4) | 0.0.1 |  | Google Analytics 4 channel of the DMLab profit suite for Magento 2: adds the pr… |
| 2026-12-22 19:37:42 | [ecourty/markdown-negotiation-bundle](https://www.nuget.org/packages/ecourty%2Fmarkdown-negotiation-bundle) | 1.0.0 | Edouard Courty | Symfony bundle serving Markdown (Accept: text/markdown or .md) from Twig-render… |
| 2026-12-22 19:58:21 | [zippendo/module-shipping](https://www.nuget.org/packages/zippendo%2Fmodule-shipping) | v0.1.0 |  | Live shipping rates and service point selection at your Magento 2 checkout, and… |
| 2026-12-22 20:17:40 | [zadro/sendy](https://www.nuget.org/packages/zadro%2Fsendy) | v1.0.0 | Dario Zadro | PHP client for the Sendy.co API: subscribers, lists, brands and campaigns. Need… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
