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

## Latest list — 2026-12-23 12:21 UTC

New packages created between 2026-12-23 11:21 UTC and 2026-12-23 12:21 UTC.

[Full CSV](data/new-packagist-packages-2026-12-23T12-21-48-278397Z.csv)

| Created (UTC) | Package | Version | Author | Description |
| :------------ | :------ | :------ | :------ | :----------- |
| 2026-12-23 11:21:39 | [stijnhau/rich-text-bundle](https://www.nuget.org/packages/stijnhau%2Frich-text-bundle) | v0.1.0 |  | One set of rich text rules for Symfony apps: which HTML a post or a page may ho… |
| 2026-12-23 11:27:20 | [alexandrebulete/ddd-portfolio-bundle](https://www.nuget.org/packages/alexandrebulete%2Fddd-portfolio-bundle) | 1.1.0 | Alexandre Bulete | A portfolio as a reusable DDD Bounded Context: works (drawings, paintings, apps… |
| 2026-12-23 11:31:13 | [paticonnect/laravel](https://www.nuget.org/packages/paticonnect%2Flaravel) | v1.0.0 |  | Send managed WhatsApp updates through PatiConnect |
| 2026-12-23 11:35:14 | [easysendsms/laravel-notification-channel](https://www.nuget.org/packages/easysendsms%2Flaravel-notification-channel) | v1.0.0 | easysendsms | Send SMS notifications in Laravel through the easysendsms REST API. |
| 2026-12-23 11:39:27 | [receiptedit/receiptedit](https://www.nuget.org/packages/receiptedit%2Freceiptedit) | v1.0.0 | ReceiptEdit | Official PHP client for the free ReceiptEdit API: invoice and receipt PDFs, EU… |
| 2026-12-23 11:44:24 | [apermo/food-with-friends](https://www.nuget.org/packages/apermo%2Ffood-with-friends) | v0.1.0 | Christoph Daum | Plan a meal with friends: requests, pledges and a shopping list. |
| 2026-12-23 11:45:28 | [concrete5-community/mcp_server](https://www.nuget.org/packages/concrete5-community%2Fmcp_server) | 0.1.0 | Michele Locati | A ConcreteCMS package that lets AI agents work with a website, by making it a M… |
| 2026-12-23 11:50:21 | [beepyio/beepy-laravel](https://www.nuget.org/packages/beepyio%2Fbeepy-laravel) | v0.1.0 | Joystery Ltd | Beepy for Laravel: a notification channel, a facade and a webhook check for the… |
| 2026-12-23 12:01:05 | [krombox/module-sat-shipping](https://www.nuget.org/packages/krombox%2Fmodule-sat-shipping) | 1.0.0 | Roman Kapustian | Magento 2 module for SAT shipping carrier integration |
| 2026-12-23 12:02:38 | [s2j/wp-help-tab](https://www.nuget.org/packages/s2j%2Fwp-help-tab) | v0.0.2 | Koutarou ISHIKAWA | WordPress contextual help tab renderer for Markdown and plain-text documents. |
| 2026-12-23 12:08:01 | [spotgoldvalue/scrap-lot](https://www.nuget.org/packages/spotgoldvalue%2Fscrap-lot) | v0.1.0 | SpotGoldValue | Add up a mixed lot of scrap gold and see what percentage of melt value a buyer… |
| 2026-12-23 12:18:13 | [lufox/lf-be-email-confirm](https://www.nuget.org/packages/lufox%2Flf-be-email-confirm) | v0.1.0 | Lufox Digital GmbH | Backend email change confirmation - Backend users confirm a change of their own… |

## Data source

Data comes from the [Packagist.org API](https://packagist.org/apidoc),
operated by packagist.org. Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by packagist.org or
the Composer project.
